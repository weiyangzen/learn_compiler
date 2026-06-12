# Research: sources/distcc/include_server/test_data/distcc/src/emaillog.h

## Purpose
Declares an error-reporting email hook used by distcc pump-mode logging.

## Important APIs/Data Structures
- `DCC_EMAILLOG_WHOM_TO_BLAME`
- `dcc_please_send_email()`
- `dcc_setup_log_email()`
- `dcc_maybe_send_email()`
- `dcc_add_file_to_log_email(description, fname)`

## Control Flow
Callers initialize email logging, mark that a report should be sent, add relevant files, and then conditionally send at process end.

## Dependencies
No explicit includes here; it exposes a small standalone interface.

## Integration Points
`distcc.c` calls `dcc_setup_log_email()` during startup and `dcc_maybe_send_email()` on exit, making this header part of the client lifecycle.

## Risks
The hardcoded recipient macro shows that this path was intended for a specific operational environment. Tests using the header should avoid assuming generic deployment semantics.

## Test/Build Signals
The small API surface and single constant make this a lightweight declaration fixture, but it still contributes realistic production wiring to `distcc.c`.
