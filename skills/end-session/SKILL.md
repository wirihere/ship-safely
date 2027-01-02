---
name: end-session
description: Hand a project over cleanly at the end of a working session. Activates when the user says "end a session", "wrap up", "hand this over", or "I'm stopping here". Verifies every claim against the real system before writing it down, updates the project's state file, commits, and writes the next session's instructions into that state file (replacing the previous session's, never appending).
---

# End a Session

One principle: **the next session starts from what you wrote down. If it's stale, they act on a lie.**

A handoff is not a summary of what you did. It is a correct description of
**where things actually are now** — which is a different thing, and the gap
between them is where the next session wastes its time.

## The order matters: verify, then write

**Do not write the handoff from memory or from the conversation.** By the end of
a long session your memory of the system is a mix of what was true at the start,
what you changed, and what you *intended* to change. Check the real thing.

For every claim you are about to write down, and every claim already in the
state file:

1. **Check it against the live system.** The service's API, the production
   database, real DNS, the deployed version. Not the repo, not your notes.
2. **If it's wrong, say so explicitly in the commit message.** "This said X; it
   is actually Y" is far more useful to the next session than a silent edit.
3. **If you can't verify it, mark it unverified.** An honest "not checked" is
   safe. A confident wrong statement is not.
4. **Timestamp what you did verify.** "Re-read from the live API at
   <date/time>" tells the next session how much to trust it and when to
   re-check. A bare fact with no date reads as permanently true.
5. **Check that anything scheduled has actually run.** Crons, queues, sync
   jobs, backups, scheduled reports. Don't check that they are *configured* —
   check the last time each one really executed, and compare that to when you
   last changed the thing it runs. Something that silently stopped, or that has
   not run since your changes went out, is invisible in every other check you
   do, and it means your work is untested no matter how good the code is. This
   is often the single most important line in the handoff.

   **And beware checking too soon.** A read taken moments after a scheduled slot
   can miss the record of the run that just happened — the job fires, writes its
   row a beat later, and your query returns the previous one. That produces a
   confident "it never ran" in the handoff about a job that ran fine, which is
   worse than not checking: the next session goes looking for a fault that does
   not exist. If a scheduled thing looks dead, wait past its next slot and look
   again before writing it down.

   **A last-run time alone cannot tell you a job is healthy — check what it was
   supposed to PRODUCE, and what it CONSUMES.** A job can fire perfectly on
   schedule and achieve nothing every time, because the work it does fails a
   check inside it, or its input queue is empty, or its output is rejected
   downstream. From the outside that looks identical to a job that stopped
   running. So make three reads, not one: when it last ran, whether the thing it
   creates has appeared since, and the state of whatever it works through.
   Anything marked failed or errored in that queue is the actual diagnosis, and
   it is usually one query away.

   **Then check the recorded run times against the schedule it is configured
   with — as days and hours, not just "recently".** If the timestamps do not
   land where the configuration says they should, the notes' reading of that
   schedule is wrong, not the scheduler: day-of-week and timezone conventions
   differ between tools, and a written-down "runs Tuesdays" is an assumption
   nobody re-derived. Two recorded runs are enough to see the real interval.
   Getting this wrong sends every future session hunting a dead job that is
   running fine — and it survives handoff after handoff, because each one copies
   the claim rather than re-measuring it.

   **And tell "ran and failed" apart from "never ran" before you call either one
   a fault.** A job that fired and died leaves a record with a start and nothing
   after it; a job that never fired leaves no record at all. Both read as a
   missing run, and they need opposite repairs: the first is the job's, the
   second is almost always the machine's — it was asleep, off, on battery, or
   nobody was signed in, and many runners refuse to start in those states by
   design. Read the machine's own record for that slot (power source, sleep and
   resume, boot and shutdown events) before writing "dead" or "broken" down,
   and say which of the two it was. A dead job needs a repair; a sleeping
   machine needs its owner — and a handoff that mixes them sends the next
   session chasing a fault that is not there. Then check what the missed run
   *owed*: one that fills only the nearest slots may have had nothing to do
   because they were already filled, and that is a different message to its
   owner than "your output is missing".

6. **Ask whether a failing alarm is telling the truth before you repeat it.** A
   monitor, health check or test that reports a problem is a claim, not a fact.
   Two things make that claim wrong in opposite directions, and both are common
   at handoff time: a check whose *own logic* is broken (so it fails on correct
   behaviour), and a check whose thresholds no longer match how the system
   normally behaves (so a routine state reads as a fault). Either way it will
   have been failing for a while, which is exactly why nobody looks at it any
   more. Before writing "X is unhealthy", verify the underlying thing
   independently. If the alarm is wrong, say so in the handoff and fix or flag
    the alarm — **a permanently-failing check is a safety net that has been
        switched off without anyone deciding to.**

    **The same goes for a fault reported by ANOTHER AGENT, SESSION OR JOB** — a
    "this has vanished" note, a count, a close-out summary in a shared file. It
    is that agent's claim about the system, read through its own query, and
    that query is often narrower than the thing: it matched three ids where the
    rows sat on four, it filtered on a date format the data does not use, it
    read before the last write landed. The note reads exactly like a finding
    because it sits in the same file as your own. Re-read the thing with your
    own query before you repeat it to the owner or into the state file — and
    where it was wrong, correct it in the place the NEXT reader will meet it,
    not only in your own report.

6a. **Before you report that something broke a rule, re-read the rule from its
    source, in full.** A check you run by hand is only as right as the law it
    applies, and the confident false alarm usually comes from a rule remembered
    rather than read: a limit applied from memory, a later section of the policy
    never opened, an exception its owner added the same day. The count is then
    honest, the law is stale, and the owner is told they broke their own rule —
    which makes them doubt every later alarm from the same source. So before you
    write "over the limit", "not allowed" or "against policy" anywhere, open the
    rule's home document and read all of it, searching for the exception words
    ("on top of", "extra", "except", "never count"). **And if a false alarm has
    already gone out, correct it to the same person, in the same channel, as soon
    as you find it** — a correction that lives only in a file leaves the wrong
    claim standing with the one person who acts on it.

7. **Check what is actually DEPLOYED against what you committed — and check
   whether anyone else committed while you worked.** Deploying ships everything
   that is committed, not just the change someone had in mind, so a deploy by
   another person (or another session) can put your work live without anyone
   deciding to. Equally, a deploy you assume happened may not have. Compare the
   live version id and its timestamp against your commit log before writing a
   single word about what is or is not live. If two sessions ran on the repo at
   once, say so in the handoff — it explains commits and deploys that otherwise
   look inexplicable to the next session.

   **And do not answer "what is deployed" from version ids alone — probe the
   running system.** Many deploy tools ship the working DIRECTORY, not a commit.
   When a checkout is shared, code that exists in nobody's git history can be
   live in production: someone's uncommitted work was in the folder at the
   moment a build was cut. Comparing version ids to your commit log cannot see
   that, because there is nothing in the log to see. So for anything that
   matters — a route that should require a login, a feature that should still
   be switched off — **ask the live system directly and compare the answer to
   what the code in your tree says it should be.** A difference means something
   is deployed that nobody committed. This is also how you discover that a
   privileged endpoint went out without its guard, which no amount of reading
   git will ever tell you.

8. **Check which branch is actually deployed, and whether the default branch
   would undo it.** "What is deployed" is not only a version id — it is a
   version id *from a branch*. When production is running a feature branch,
   the default branch is no longer a safe thing to deploy: shipping it would
   silently remove live work. Compare the deployed build to the default branch
   and, if they differ, say so at the very top of the handoff in those words.
   A next session that assumes "deploy the main branch" is the normal, safe
   action will undo everything without being warned by anything else.

9. **Assume another session may be LIVE in the same checkout right now — not
   just in the history.** A live one switches branches under your running dev
   server (which hot-reloads, so you silently test the wrong code), owns the
   processes you're about to kill as "orphans", and deploys while you work.
   Before you switch branches, kill a stray process, or clean up, check what
   is running and whose it is — and if two sessions shared the checkout, the
   handoff must say which branch each one owns.

   **And more than one server can hold the same port at once, which corrupts
   your verification rather than failing it.** The obvious assumption is that a
   port is taken or free. It is not: several processes can end up listening on
   one, and requests are answered by whichever — so the same probe gives
   different answers minutes apart, and a result produced by somebody else's
   build reads as a fault in yours. It sends you debugging code that is not
   running. So before you believe any locally-served result: **list every
   process on that port, read each one's command line to see which working
   directory it was started from, and start your own on a port nothing else is
   using.** Two further things this teaches, both learned the expensive way:
   stopping the wrapper you launched does not necessarily stop the server
   process it spawned, so check the port again after killing something; and
    never kill a process by port alone — confirm from its command line that it
    is yours, because the one you are about to take down may be the other
    session's.

    **And "another session" includes work on a machine you are not sitting
    at.** A job started over a remote shell, a container, a scheduled task on
    a server — none of them show in the local process list, so "nobody else
    is writing" checked only locally says nothing about the store that
    matters. Before you conclude you are alone with a shared resource, list
    processes **where the work happens** (the server, the container), not
    only where you are typing. A remote-shell call that has been hanging far
    longer than its command should take is often exactly such a job: the
    call stays open while its background child runs.

    **And a remote call that cannot authenticate does not fail — it waits.** A
    typed remote-shell command given a key file that is missing or misnamed
    falls back to asking for a password, and in an unattended session nobody
    answers: the call sits on the prompt until a timeout kills it, taking every
    command queued behind it with it. Keep remote calls to one per line, and
    pass the client's "no prompts" option (batch mode) so a missing key fails in
    a second instead of hanging for minutes.

    **And "another session" includes the OWNER, working by hand or through a
    live agent on the same shared DATA store** — a queue, a schedule, a
    database — not only a code checkout. A store can be rewritten between two
    of your reads and nothing in a process list will tell you: the write took
    a second and the writer is idle again. So judge every write you are about
    to make on its own. A single row, guarded by its key AND its current
    state, cannot collide destructively with anyone — make it, and tell the
    owner in the same breath. A DELETE, or any change to a row the other
    writer moved in the last hour, can wait until the store is quiet; and
    when the owner is reachable, a one-line message naming the default action
    beats acting on top of their live work. What you must never do is decide
    from a read taken before their rewrite — a handoff written against a
    shared store is stale the moment a live session is seen.

    **And a repo you do not own can carry a secret in plain sight.** A git
    remote's address often has a token inside the URL
    (`https://user:token@host/…`), so `git remote -v`, `git config --list`
    or printing `.git/config` writes that credential straight into your
    session log — which every later session reads. Before printing any
    config, ask whether a credential could be embedded in it: read only the
    host and path, or redact anything between `//` and `@` before it reaches
    the screen. If one has already been printed, say so to the owner and
    never copy the value into any file.

10. **A freshly deployed system can lie to you for a few minutes.** Caches,
   CDNs and edge networks serve the previous copy while a rollout propagates,
   so a check run straight after deploying can report the old behaviour — or
   the old *content* alongside the new. This corrupts the one step everything
   else here depends on. Verify with a fresh session and a cache-busting
   request, and if a result contradicts what you just shipped, re-check before
   believing it in either direction. Reporting "the fix didn't work" when it
   did is as damaging as the reverse.

11. **If your usual access breaks, reach the same fact another way — and never
   carry the old tool's conventions across.** A stored login expiring mid-session
   is common, and the temptation is to write "could not verify" for everything
   that depended on it. Usually another route exists: the service's REST API with
   a token from the project's own secrets, a web dashboard, an admin endpoint on
   the running system. Take it, and record in the handoff which route you used
   and why, so the next session isn't blocked by the same expiry.

   **But treat the substitute as a different tool, because it is.** The same data
   through a different interface can be ordered, paginated, named or filtered
   differently — most dangerously, **a list the CLI returns oldest-first may come
   back newest-first from the API.** Habits formed on one silently produce a
   confident wrong answer on the other, and "what is currently deployed" is
   exactly the kind of fact this corrupts. Never take the first or last element
   of a list to mean newest: **sort explicitly by the timestamp**, and sanity-check
   the result against something you did yourself this session.

12. **Recompute every derived number. Never carry one forward and adjust it by
   feel.** State files accumulate figures that are really measurements of the
   system — how far one branch is ahead of another, how many rows, how many
   checks a suite runs, how many places quote a value. Each session reads the
   last number, reckons it has gone up a bit, and writes a slightly bigger one.
   Nobody ever re-measures, and after a few sessions the figure is wrong by a
   factor. It is convincing precisely because it has been there for ages and
   keeps changing, which reads as maintenance. **If a number can be produced by
   a command, run the command.** If it cannot, say where it came from and that
   it is an estimate. And when you find one that was wrong, say so in the
   handoff and in the commit — a silently corrected number teaches the next
   session nothing, and the same drift starts again.

   **Some numbers cannot be stated without changing them — say which commit
   they belong to.** A count of commits, of files changed, of lines in the state
   file: writing it down is itself a change, so the figure is stale the instant
   it is committed, and the correction is stale again. Do not chase it. Name the
   point it was true at — "N as of commit abc1234" — so the next session can
   tell whether the drift since is one handoff commit or six months of work. A
   bare number with no anchor invites exactly the adjust-by-feel habit this step
   exists to stop.

   **A count produced by a SEARCH is only as good as the search, and searches
   fail quietly in one direction — low.** Before writing "this appears in N
   places" or "there are no more of these left", ask what your method cannot
   see. A pattern with a fixed amount of context around it silently drops
   matches near the start or end of a line; a length cap drops the long ones; a
   search of source text counts things nobody can see, while a search of visible
   text misses the ones assembled at runtime. Every one of those under-reports,
   and an under-report reads exactly like good news: fewer places to fix, job
   nearly done. **Cross-check with a second method that fails differently, and
   if the two disagree, believe the larger number until you have read the extra
   matches yourself.** A number that is too low is worse than no number, because
   it converts "we do not know how big this is" into a confident finish line.

   **And take the reading at the END, not when you first look.** A number can go
   stale inside the same session that measured it: you count something, keep
   working, change or commit the very thing you counted, and hand over a figure
   that was right an hour ago. It is the identical failure to carrying one
   forward between sessions, except it happens to a number you personally
   verified — which is exactly why you will not doubt it. Measure in the same
   pass as writing the handoff, after the last change lands, and if it moved
   since your earlier reading, say so.

13. **Grep the state file for the values you just superseded.** Having written
   the new numbers, search the whole file for the OLD ones — the previous
   version id, the previous branch head, the previous counts, the phrase that
   has just stopped being true ("not deployed", "nothing built yet"). A state
   file repeats its key facts in several places: a summary at the top, a table
   further down, an aside in a list. Updating the section you were looking at
   and leaving the other three is the most common way a handoff ends up
   contradicting itself, and the copies you miss are the ones nobody was
   thinking about — which is exactly why the next session believes them. This
   is mechanical and takes a minute.

14. **Before writing "tested" or "all passing", check the test actually reached
   the thing.** A suite can go green without exercising the code at all —
   because auth silently failed and every request got a login page, because a
   fixture no longer matches a state the system permits, because the run hit a
   cache, or because it measured a URL that does not exist and got a friendly
   error page. Nothing about that looks like a failure; it looks like success,
   and it is the most convincing wrong sentence you can put in a handoff.
   So for anything you are about to describe as verified, confirm the
   **precondition** as well as the outcome: that it was logged in, that it
   loaded the page you meant, that the assertion would have failed had the
   behaviour been wrong. Cheapest version: break it on purpose once and watch it
   go red. If you cannot show it failing, you have not shown it passing.

14a. **Before believing any result, confirm the EDIT that produced it actually
   landed.** Scripted find-and-replace — a one-liner, a small script, a bulk
   rename — reports success whether or not it matched anything. Line endings,
   invisible characters, an em dash, a quote style, or text that moved since you
   last looked are all enough to make it match nothing, and it exits cleanly and
   prints its own confidence.

   That corrupts the checks either side of it. A verification run then measures
   the *unchanged* system and reports it as fixed. Worse, it silently defeats
   step 14's "break it on purpose": the break is never applied, the check passes,
   and you write down that a check is a real discriminator when you have just
   proved nothing at all — the exact failure the whole step exists to catch.

   So make the replacement itself fail loudly when it matches nothing: assert on
   the match, use a tool that errors on a missing target, or read the file back
   and confirm the new text is there and the old text is gone. **One line of
   output saying "changed" is not evidence. The changed file is.**

   **And never hand-type an identifier that a later step must match.** An id or
   name copied by eye drops or swaps a character often enough to matter, and it
   fails silently in every step after it: the fix matches no row, a list of
   "known items" quietly stops covering what it claims to, and a check reports
   the same old fault as a new one. Read identifiers from the system's own
   output, move them by tool or script rather than by keyboard, and check each
   against the format the system uses (its length, its allowed characters)
   before it goes into a handoff, a fix list or a command.

14c. **Two ways a deliberate break lies to you, and both look like a pass.**
   Step 14 says to break it on purpose and watch it go red. That is right, but
   the watching has two failure modes of its own:

   * **The break lands on the wrong occurrence.** Search-and-replace changes the
     FIRST match, and the string you chose often appears more than once — in a
     neighbouring feature, an older copy, a comment. The edit applies, the file
     really changed, and the check stays green because you broke something it
     was never watching. Distinct from "matched nothing" (14a) and it fails the
     same reassuring way. **Confirm the break landed where you meant** — read
     the changed lines, not just the exit code.
    * **The break CRASHES the harness instead of failing a check.** An
      uncaught error aborts the run, so every check after it never executes and
      no red line prints at all. Depending on how you read the output that looks
      like a pass, or like an unrelated environment problem. A break that kills
      the run has told you nothing about the check you were testing. Make the
      check catch its own failure and report it as red.
    * **The planted faults all catch, and the real data still goes red.** A
      check that skips a whole category can carry a lookup table short of a
      LAWFUL value for years, because nothing ever reads that row: the skip
      sends those cases elsewhere. Change what the check skips over and the
      planted-fault test passes while the real data flags correct rows as
      faults. So when you change a check, prove it with two numbers, not one:
      exactly the planted count on the broken copy, and exactly zero on the
      real thing.

   And the mirror image, which is just as costly: **a check that goes red on
   CORRECT code**. The usual cause is a check matching prose — a comment or
   documentation that quotes the very thing it forbids. Nobody trusts a check
   that cries wolf, and the obvious response is to delete it, so the watching
   stops altogether. Make it read what actually runs, not what surrounds it.

14b. **A verification QUERY that fails looks exactly like one that found
   nothing — and at handoff time you are asking mostly "is anyone waiting?"
   questions, where empty is the answer you half expect.** A wrong column name, a
   renamed field, an expired token, a rate limit: each returns an error, and an
   error piped through anything that expects rows — a parser, a `grep` for the
   fields you wanted, a count — yields zero lines. Zero lines then reads as
   *"nobody is waiting"*, *"nothing has been sent"*, *"there are no leads"*, and
   that is what gets written down.

   It fails in the reassuring direction every time, which is why nobody
   double-checks it. And the schema you are querying is the one thing you did not
   write and did not review — column names drift, and the name you remember is
   often the name from a different table.

   **So prove the query ran before you believe what it returned.** Confirm the
   response actually contains a result set rather than an error, or re-ask with a
   count you already know is not zero, or select the row without the filter first
   and read its real column names. Do this especially for the queries whose whole
   purpose is to come back empty. **Nothing is a finding; an error pretending to
       be nothing is a lie you are about to hand to the next session.**

    **And "not found" can mean "moved", not "gone."** A table, a file, a folder
    or a channel that was there yesterday and answers "does not exist" today may
    have been relocated by its owner between your reads — into another database,
    another path, another account. The query ran, the error is honest, and it is
    your picture of where the thing lives that is stale. Before you report a
    loss, read the owner's CURRENT instructions (their script, config or note)
    for where it lives now, and point the probe there. A probe written against
    yesterday's location is right about the wrong place — and a confident "it
    is gone" told to the owner is a false alarm that makes them doubt every
    later alarm from the same source.

    **And a DATE filter is in the store's timezone, not yours.** A query for
    "everything from today" runs against timestamps stored in the server's or
    the database's convention — usually UTC — so in any zone ahead of it the
    filter silently starts hours into the local day and drops the morning. No
    error, no warning: a shorter list that reads as "nothing happened yet
    today". Before you trust a date-bounded count, look at the FIRST row of the
    result and ask whether the earliest record you know exists is in it; and
    when the store's zone is unknown, bound by a wide margin (a day or two back)
    and narrow in code afterwards.

14d. **Before you verify something by TRIGGERING it, ask what the trigger
   spends.** Most checks here are reads and cost nothing. But the tempting way to
   prove a fix works is to fire the thing for real — run the job, send the
   message, process the item — and some of those consume a limited resource on
   every attempt: a retry budget, a queue position, a rate limit, a one-time
   token, a credit, a slot that only comes round on a schedule.

   When they do, **testing destroys the thing it was testing**, and it fails in a
   particularly galling way: the fix is correct, the run proves it, and the proof
   costs you the item. You then hand over a smaller queue than you inherited and
   a note explaining that you did it to yourself.

   It is worst at handoff precisely because you are trying to be diligent, and
   because a second attempt feels free — the first one already "worked", so
   surely once more to be sure. That is exactly how a three-attempt budget goes
   in one sitting.

   So before firing anything: **count the attempts it has left, and ask whether a
   dry path exists** — a mode that does the real work against the real
   configuration but commits nothing, or a copy of the input to run against. If
   there isn't one, that absence is itself worth a line in the handoff, because
   the next session will face the same temptation with fewer attempts left than
    you had. **And if you must spend a real attempt, spend exactly one, after
    you have gathered every free piece of evidence you can.**

14e. **A check that asks "is X running?" will match the checker itself.** A
    process list searched for a script's name, a command line, or any string
    that also appears in your own query returns the shell running that query —
    and prints a confident "RUNNING" for something that is not. It always fails
    in the alarming direction, and the cost lands on whatever decision hung on
    the answer: a "writer alive, don't touch the queue" that was really just
    your own probe, a "job still going" for a job that finished hours ago.
    **Name the thing by what it IS, not by a string you typed:** filter on the
    process name as well as the command line (a script run by an interpreter
    never shows up as a shell), and exclude your own process id explicitly.
    Then look at what matched — name, start time, full command — before
    believing either answer; a list whose only row is your own probe is a
    "no", and a list with no rows might be a query that never ran.

15. **When the state file says something has NEVER happened, go and look in the
   place that would record it if it had.** "No customer has reviewed yet", "no
   refund has ever been processed", "nothing has been sold", "that job has never
   run" — these are the easiest claims in the whole file to carry forward,
   because nothing ever prompts you to check them. There is no failure to
   investigate, no alarm going off, no number that looks odd. They simply sit
   there being quietly repeated, and each session that repeats one makes the
   next session trust it more.

   They are also the claims that go stale most suddenly, because the thing they
   describe usually happens exactly once and then is true forever. The cost of
   checking is one count against the store that would hold it. The cost of not
   checking is a handoff that tells the next session a milestone has not been
   reached when it has — so they go looking for a fault in a system that just
   started working, or they leave a feature switched off that is now live and
   unwatched. **Count the rows. It takes seconds and it is the cheapest way to
   catch the change nobody was watching for.**

16. **Count what is sitting in a queue waiting for a HUMAN, right now.** Not
   what a job did, not what a number says — what has arrived and is waiting on
   a person: an application awaiting approval, a payout awaiting sign-off, a
   message nobody answered, a request pending review, an invitation accepted
   but not acted on. These are invisible to every other check here. No alarm
   fires, no test fails, no figure looks odd — the system is behaving perfectly
   by holding the item and waiting, which is exactly the problem.

   They also arrive on someone else's schedule, so one can land in the last hour
   of a session that started before it existed. And the cost of missing one is
   paid by a real person who is waiting and hearing nothing, which is a different
   and worse kind of cost than a stale number.

   **One count per queue, and name anyone who is waiting at the very top of the
   handoff** — above the technical state, because a person waiting outranks a
   version id. If the state file describes someone as not having responded,
   this is also the check that discovers they have.

17. **For anything you shipped that acts on a population, count how many
   actually qualify TODAY — and write the number down.** A new feature can be
   correct, deployed, fully tested and still reach nobody, because the group it
   selects for happens to be empty or tiny right now: everyone is already
   excluded by one of its own conditions, or the records it looks for do not
   exist yet.

   From the outside that is indistinguishable from a broken feature. It produces
   no output, no alarm, no error — and the next session, told the thing is live,
   reads the silence as a fault and goes hunting for one. That is a whole
   session spent proving nothing was wrong.

   So run the selection the feature itself runs, against the real data, and
   report the count with the reason: how many qualify, and which conditions are
   excluding the rest. Then say plainly in the handoff whether silence is the
   **expected** outcome for now, and name the specific thing to look at before
   anyone concludes otherwise — the log, table or tag that would show it having
    fired. This costs one query and it is the difference between "quiet because
    there is nothing to do" and "quiet because it is broken", which nothing else
    in this checklist can tell apart.

    **And for a job whose first real run is still ahead, read what its first
    pick will be, by name.** Nothing has been produced yet, so "last run OK"
    proves only that it starts. Walk its input in the order the job chooses
    from it (file order, queue order) and name the record the first run will
    act on. A placeholder survives every shape check — a `tbc@` address, a
    "TODO" row, a sample entry each looks valid to a format test — and goes
    out the door first, because nobody put a real one in front of it.

18. **A task list is a claim about completion — read what each ticked box SAYS,
    not whether it is ticked.** A box gets ticked for "dealt with this session",
    and what was dealt with can be a blocked or parked task: the box is ticked,
    its own text says nothing was done, and the prose handoff says to finish it.
    A session that trusts the ticks reports "no work" and exits. So before
    concluding a list is complete, read every ticked item's text for *blocked*,
    *parked*, *skipped*, *not done*, and reconcile it against the prose handoff
    and the live system — the live system wins. And when you leave such a list
    yourself, leave a blocked or parked task **unticked with the reason and what
    would tick it**; never tick a box to mean "attempted".

19. **A standing command in a checklist can itself be broken — test it once.**
    "Run X every time" is a claim like any other, and it fails quietly: the
    command was retired by a tool upgrade, or was written from memory and never
    existed. Every session that runs it sees the same error, works around it or
    skips it, and the step is silently switched off for days while the checklist
    still lists it. So when you verify a handoff, **run each standing command
    yourself and read its output** — not just its exit code. If it fails, fix the
    command (or the tool) the same turn and say so; if you cannot, strike the
    step and say why.

19a. **A standing DESCRIPTION of someone else's screen breaks the same way, and
    quieter.** A route written as "open the page and take the X links" quotes a
    button, menu or notice name as the screen showed it last time, and sites
    relabel and redesign without warning. Nothing errors: the step still runs,
    the name matches nothing, and the empty result reads as "there was nothing
    to read". So when a route brings back less than it did last time, or
    nothing, **check the names against the live screen before concluding the
    source went quiet** — open the real page and compare each name the route
    relies on with what is there now. Where one has changed, correct the state
    file the same turn and date the correction.

Stale-but-plausible entries are the dangerous ones: a finished task still listed
as pending, a credential that has been rotated, a value that changed. The next
session has no reason to doubt them.

**Beware the entry that was true when written and is now actively misleading.**
The worst kind points the next session in a *safe-sounding* direction that is no
longer safe — "this code is not deployed" when it now is, "this job has no
payment record" when it now has one. A stale warning is more dangerous than a
stale fact, because it is written to be obeyed.

20. **If a rule changed this session, change it everywhere a scheduled job or
    other agent reads it — before that job's next run.** An unattended job keeps
    obeying its own copy of the old rule, sees your change as a fault, and
    "repairs" it overnight. List every job that writes to the thing you changed,
    correct each one's instructions and any task already queued for it, and put
    its first run under the new rule in the handoff as the first thing to check.

## What the handoff must contain

- **Current state.** What is deployed, what version, when. What is running.
- **What changed this session,** in outcomes not commits.
- **What is open,** ordered, with enough context to act without this
  conversation. Anything needing a human decision, flagged as such.
- **What was deliberately NOT done, and why.** Otherwise the next session
  "fixes" it and undoes a decision.
- **Where the work lives.** If anything from the session sits on an unmerged
  branch or in an undeployed commit, name the branch and head commit, and
  spell out what putting it live requires — in order, including anything that
  must happen BEFORE the deploy (a migration, a config value, a third-party
  setup step). Work that isn't on the default branch is invisible to a next
  session that never thinks to look, and a deploy checklist without its
  ordering is how the ordering gets violated.
- **Traps.** Credentials with surprising scopes, environments that differ,
  commands that look safe and aren't, anything that cost you time to discover.
  This is the highest-value section and the one most often skipped.
- **Anything corrected,** called out as a correction.

Money, data loss and security items go first, not buried in a list.

## Where it goes

- **The project's own state file** — `CLAUDE.md`, `AGENTS.md`, or whatever that
  project uses. Update it **in place**. Do not append a new dated section each
  session; that produces a changelog nobody reads and contradictions nobody
  notices.
- **Long detail** goes in a dated doc under `docs/` or `reports/`, and the state
  file links to it.
- Keep general working rules out of it — those live here. Only what is specific
  to that project goes in that project.
- **If the work landed somewhere other than the project whose state file loads
  automatically, update that state file anyway — to say the work was elsewhere.**
  A session often runs from one project's folder while the actual change goes
  into another repo, a shared library, or a third-party dashboard. The state
  file that opens next is the one you were sitting in, and if it is untouched it
  silently implies nothing happened and its figures are current. Both readings
  are wrong. Write one line at the top naming where the work went, and say
  plainly that nothing in this project moved.

  **Then do not re-assert that file's existing figures as if you had checked
  them.** You did not — you were working elsewhere, and re-verifying an entire
  unrelated project is a session's work on its own. Blanking them is worse.
  **Split the block instead: what you re-read this session with today's
  timestamp, and what is carried forward with the timestamp it originally had,
  under a heading that says so.** A single undifferentiated list makes the
  oldest entry look as fresh as the newest, which is exactly the failure this
  whole procedure exists to prevent. Re-check the cheap, high-consequence ones
  regardless — what is deployed, and whether the scheduled jobs are still
  running — because those are what an unrelated session is most likely to have
  broken without anyone noticing.

## Improve this procedure as you use it

**If you notice something this procedure missed, add it here — don't just do it
silently and move on.** You are the only one who sees the gap, and only at the
moment you trip over it. By the next session it is forgotten.

So: while running the handoff, if you find yourself doing a useful check that
isn't written here, or wishing a step existed, **edit this file, then tell the
user plainly what you added and why.** Do not ask permission first — a missing
step in a checklist is a bug in the checklist, and fixing it is part of the job.
Do say what you changed, so they can push back.

Two rules on what goes in:

- **Keep it generic.** This procedure runs across many different projects with
  different state files. Write the transferable lesson, not the project it came
  from — no project names, no service names, no file paths, no specific
  values. If a step only makes sense on one project, it belongs in that
  project's own state file, not here. A good test: strip the project you were
  working on out of the sentence, and see whether it still says something
  useful.
- **Only add what would have changed the outcome.** A step that would have
  caught a real problem, or saved real time. Not everything you happened to do.
  A checklist nobody finishes is worse than a short one.

The same applies in reverse: if a step here turns out to be wrong, misleading,
or no longer worth doing, change or remove it and say so.

## Write the next session's instructions into the state file

**Do not hand the user a prompt to copy and paste.** The state file is loaded
automatically when someone opens the project, so the instructions for the next
session belong *in it*. Anything that needs copying gets forgotten, pasted
stale, or pasted twice.

Put a single **"Start here"** block directly under the project's title and
one-line description, above every other section — the first thing after the
reader knows what the project is. If a block already exists somewhere else in
the file, move it; never add a second.

**Replace it wholesale every session. Never append, never leave two.** Delete
the block the previous session wrote and put yours in its place — the whole
point is that exactly one set of instructions exists and it is always the
current one. Wrap it in markers so the next session can find and replace it
without guessing:

```
<!-- NEXT-SESSION:START -->
## ▶ Start here — written <date>, end of session
...
<!-- NEXT-SESSION:END -->
```

**The markers are exact, bare and on their own lines** — no prose inside the
tags, nothing else on the line. Find an existing block by searching for the
substring `NEXT-SESSION:START`, never for the whole comment: a marker with a
note baked into it, or wrapped onto two lines, will not match and you will
append a second block instead of replacing the first.

**Before writing, deal with what is already there:**

- **No markers, but a "Start here" / "Next session" section exists** — delete
  that section and write a marked block in its place. Say so in the commit.
- **A START with no END, or markers that don't match** — delete from the START
  marker to the next `---` or top-level heading, then write a clean block.
- **More than one block** — keep none of them. Write one fresh, and say in the
  commit message that duplicates were removed.
- **No state file at all** — create one at the repo root (`CLAUDE.md` unless the
  project uses something else) and put the block in it.
- **A state file that isn't Markdown** — use that file's own comment syntax, or
  a plain `=== START HERE ===` / `=== END START HERE ===` pair. The visible
  heading is the only boundary a human sees in a rendered view, so keep it.

The block contains:

1. **What to read, in order** — the last session's write-up, anything mandatory
   before touching risky areas, then the state section.
2. **"Verify before you trust this."** Say when the figures were last checked
   against the live system, and name how to check them. You have just spent a
   session discovering that written-down claims go stale; assume yours will
   too. Make clear that reporting a mismatch is useful work, not a detour.
3. **The next one to three jobs, concretely and in order** — specific enough to
   act on without this conversation, including what "it worked" looks like.
4. **The project-specific constraints only** — who can approve a deploy here,
   which doc is mandatory before which code, what must never be touched. Point
   at the general rules file for the rest rather than restating it: general
   rules are already loaded every session, and a second copy is free to drift.

Keep it short enough to be read every time. Everything long goes in the dated
session doc and gets linked from point 1.

Then tell the user, in a sentence, that it is written down and they don't need
to paste anything.

## Then commit

Commit and push. The commit message is part of the handoff — say what was
corrected and what is still open, not just "update docs".

**Then confirm the push actually landed** — compare the local and remote head
commits. Some repos push automatically on commit and some don't, so a
successful commit is not evidence of a successful push. A handoff that exists
only on your machine is not a handoff.

If you touched more than one repo this session, check every one of them.

Commit any change you made to this procedure too, and say in the message what
prompted it.

## Hard rules

- **Never write a claim you have not checked.** Mark it unverified instead.
- **Never leave a contradiction in the state file.** If two entries disagree,
  find out which is true and delete the other.
- **Never quietly drop something that is still broken** because the session ran
  long. Unfinished is fine; invisible is not.
- Clean up test data and temporary files before you finish.
- **Before deleting any working directory, check whether it contains a LINK to
  something shared.** Sessions routinely link a throwaway copy to a shared
  dependency folder to avoid a slow reinstall. A recursive or forced delete can
  then follow that link and destroy the *shared* thing, not the copy — and the
  damage is close to invisible, because the top-level entry count of the shared
  folder is unchanged and only something deep inside is gone. It surfaces later
  as a build failing on a missing package, in a session that has no idea a
  cleanup caused it. **Remove the link first, confirm it is gone, confirm the
  shared folder is still intact, and only then delete the directory.** If a
  forced delete fails with a permission error, treat that as a warning and look
  before overriding it — a partial delete may already have happened.
- **Restore any file you overwrote from version control, not from a backup you
  made yourself.** Sessions that stage a file temporarily — copying a working
  file over a shared entry point, then putting it back — routinely restore the
  wrong thing, because the backup was taken after the first overwrite rather
  than before it. `git checkout -- <file>` is the only restore that is
  certainly correct. Then confirm the file is what it should be, not merely
  that a restore command ran, and check no `.bak` files were left behind.
- If the session ended mid-task, say exactly where it stopped and what the next
  concrete step is.
- **Never leave a gap in this procedure unwritten.** If the handoff needed a
  step that isn't here, add it and say so — see "Improve this procedure as you
  use it" above.
