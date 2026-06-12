# Research: sources/distcc/src/emaillog.c

## Purpose
`emaillog.c` implements distcc-pump's discrepancy-email capture and delivery path. It accumulates debug logs and selected file contents into a temporary mail body, then optionally sends it through `/bin/mail`.

## Important APIs/Data Structures
- Global state: `should_send_email`, `never_send_email`, `email_fname`, `email_fileno`, and `email_errno`.
- `dcc_setup_log_email()`: enables the feature when `DISTCC_ENABLE_DISCREPANCY_EMAIL` is set and installs a file-backed debug logger.
- `dcc_please_send_email()`: marks that an email should be sent later.
- `dcc_add_file_to_log_email(...)`: appends a labeled file section into the mail body.
- `dcc_maybe_send_email()`: forks and execs `/bin/mail` if sending is enabled and requested.

## Control Flow
Initialization checks the opt-in environment variable, creates a temp file, opens it, and raises trace verbosity so debug logs land in that file. Later, callers may append captured artifacts such as server stderr. At process end, `dcc_maybe_send_email()` resolves the blame address from `DISTCC_EMAILLOG_WHOM_TO_BLAME` or the compiled default, warns locally that an email will be sent, and forks a child that dup2s the temp file onto stdin and execs `/bin/mail -s ...`.

## Dependencies
This file depends on temp-file naming, logger registration, file-copy helpers from the bulk layer, trace/exitcode utilities, and a configured `DCC_EMAILLOG_WHOM_TO_BLAME` compile-time default.

## Integration Points
`distcc.c` initializes and finalizes the email-log lifecycle. `compile.c` decides when a discrepancy should trigger email, and `clirpc.c` appends server-side stderr into the log body.

## Risks
The feature is intentionally disabled by default and relies on an external `/bin/mail` command. The mail child process inherits an open temp-file descriptor and does not perform broader cleanup if `exec` fails, instead calling `_exit(1)`. If log file creation fails, the module preserves `errno` and reports the failure later, but no email body can be produced.

## Test/Build Signals
Useful signals are creation of the temp log file under opt-in configuration, inclusion of appended artifacts, visible warning logs about impending mail delivery, and successful child exec of `/bin/mail` with the expected subject and recipient.
