---
name: remote-server-panel-work
description: Work on a remote server and panel
---

# Work on a remote server and panel

## Verify the live baseline and name the exact place before you instruct

- Ask the user to show the current server file with grep or cat output before you write a patch or a sed command for that file.

- Compare the server output with your local copy and treat any difference as a stale baseline.

- Regenerate the patch from the current server state when the server file differs and never send a patch that includes a hunk the server already has.

- Ask the user to confirm the exact file path and the exact line content before a large edit.

- Name the exact step and the exact field before you tell the user to change a value.

- Distinguish the credential provider step from the inbound step and from the client address field and never move a value from one place to another without saying which place it belongs to.

- Ask for a screenshot or a live panel view of the exact screen before you tell the user to click a field or fill a value.

- Read the screenshot for the field name and the control type before you name the field in an instruction.

- Read a screenshot or a results table in full before you ask which device or node failed and quote the rows that decide the answer.

- Retract the earlier instruction in one sentence when a later screenshot or a user correction shows you named the wrong place or field and give only the corrected instruction.

## Prove the field, the route, the provenance and the logging before you judge

- Say the field does not exist in this version when the screenshot shows no such field and name the control that actually sets the value instead.

- Name the full route first including direct access or proxied access, the transport and the entry port.

- Judge a port, a transport setting, a certificate and a hostname only against that named route and restate the route when the route changes.

- List every route-dependent value that must change together before you ask the user to test.

- Ask how the client configuration reached each device before you propose comparing fields between devices.

- Skip field comparison when both devices imported the same configuration and ask for the client log for the failing device instead.

- Prove that logging captures the event type before you treat an empty log as proof that traffic never arrived.

- Find one recent logged event of the same kind and cite its time and kind.

- Treat a panel error as a panel result only and check the service itself with a separate live check before you call the service down.

- Separate a change that affects the handshake from a change that does not affect it before you claim that a one-sided change will break a connection.

- Name whether a server change is saved and applied before you judge its effect and treat a field that is inert on the current transport as inert.

## Change one variable at a time and hand over one service at a time

- Change exactly one variable between tests and name that variable before the test.

- Record the result of that single test before you propose the next change.

- Stop after two failed fixes on the same symptom and switch to a full chain trace before you try a third fix.

- Ask for the evidence that would separate the remaining hypotheses instead of offering another single guess.

- Test each hypothesis with a runtime check such as a row count, a log line, a direct query or a live API response.

- Determine for each node whether the central controller runs on that same machine or on a remote machine before you write any address.

- Use the loopback address only for a node that shares a machine with the central controller and use the remote address for every other node.

- Ask the user to show the current process list and the listening port before you change an address and treat a stale board value as the last report rather than live state.

- Build the unit file first and verify it with cat before you stop the old process.

- Stop the old process and start the new service immediately when the service owns a fixed port that only one process can hold.

- Verify the new process by its process id and its journal and never count a grep line as a running process.

- Finish and verify one service before you start the next service so a failure points to the service you just changed.

## Send edits and pasted commands that survive the round trip

- Prefer an anchored replace that matches the exact surrounding text over a line number range.

- Never delete a block by line numbers alone because each delete shifts the lines below it.

- Re-run grep on the file after each edit and read the surrounding lines before the next edit.

- Send one change per command and one command per message so the user can paste and verify each step in order.

- Send a full file copy when a patch fails twice or when new files must be added and name each file the user must copy.

- Wrap a multi line unit file in a heredoc with a quoted delimiter and give cat verification as a separate step before start and enable.

- Give one command per message with no label prefix on the same line as the command so the user cannot paste a label as a command.

- Label log output clearly as output to read and say which lines are not commands.

- Reissue the command in heredoc or single line form when the user reports command not found for a section header or a log line instead of repeating the same text.

- Send the user one exact psql command to run instead of raw SQL for them to paste into bash.

- Feed a SQL file through stdin from the host instead of passing a host path to psql -f because a -f path resolves inside the database container.

- Confirm the file exists on the host with ls when -f reports no such file and then use the stdin form or copy the file into the container with docker cp before using -f.

- List every configuration source before you change the startup method including unit environment, shell environment, a database settings page and files.

- Treat a setting that lives only in the old shell environment as lost after the switch and reenter it through the new startup method or a persistent store before you close the task.

## Make a container change durable before you call it deployed

- Treat a change copied into a running container with docker cp and a restart as a temporary test only and never as a deployed change.

- Rebuild the image from the committed source before you call the work deployed and record the new image id and the build time beside the deploy note.

- Warn the user in plain words when a change lives only in the running container and name the exact change that a rebuild from the old image would lose.

- Keep the source change in git and in a pull request before you rebuild so a lost image can be rebuilt from the same source.

- Check the running image id against the last built image id before you diagnose a server problem and say which image the container actually runs.

- Do not rebuild or recreate a container from an old image while container only changes are live and stop to commit or rebuild first.

## Verify with runtime evidence before you claim success

- Check the file inside the running container when the host file and the running behavior disagree and check whether the rebuild actually rebuilt.

- Check timestamps on error records and read only the recent ones when you judge whether a fix worked.

- Run a grep count for the old string and the new string across every file the rename or edit should touch including locale files and navigation files.

- Run a live check such as a curl response or a page load and read the result before you report success.

- Ask the user to confirm with a screenshot or a fresh load when you cannot load the page yourself.

- Treat a user screenshot that contradicts your claim as the truth and fix the miss before you claim completion again.

- Check journal warnings after the first start and verify the settings page or live behavior for each warning.

- Close a conversion only after a live check shows the service online and its configured channels present and not after the unit merely starts.

- Keep a dated backup of the old service file before you deploy and leave data files untouched.

- Read the psql result line such as INSERT 0 8 before you report success.

- Record the lesson with the cause and the check that would have caught it after the task ends.

## Widen an allowlist in every place that enforces it before you migrate

- Search every migration file and every live table definition for a CHECK constraint on that column before you write the migration.

- List each enforcing table by name with the constraint it carries and do not start the migration until the list is complete.

- Change every enforcing table in the same change and never fix one table now and leave another table for the next 500 error.

- Insert one row with the new value into every listed table after the migration and read the result line for each insert before you call the widening done.

- Treat a 500 when you add a new value as a missed enforcement point and return to the list until every table on it accepts the value.


## Alternatives for better results

- Use a full file copy instead of a patch when the file has drifted far from your copy or when several hunks already applied.

- Split a large rename into a long string pass first and a bare string pass second so short forms do not hide inside longer ones.

- Offer one bounded evidence step such as one screenshot or one log window when the current evidence cannot separate two explanations.
