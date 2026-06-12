# Research: sources/gcc/gcc/algol68/a68-diagnostics.cc

## Purpose
This file maps Algol 68 frontend diagnostics onto GCC's diagnostic engine, preserving source locations from parse nodes or scanner line/column data.

## Important APIs/data structures
- Central helper `diagnostic(int sev, int opt, NODE_T *p, LINE_T *line, char *pos, const char *format, va_list args)`.
- Public wrappers: `a68_scan_error`, `a68_error`, `a68_error_in_pragmat`, `a68_warning`, and `a68_inform`.
- Uses GCC `rich_location`, `diagnostics::diagnostic_info`, and `diagnostic_report_diagnostic`.
- Updates frontend-global counters through `WARNING_COUNT(&A68_JOB)` and `ERROR_COUNT(&A68_JOB)`.

## Control flow
- The central helper increments warning/error counts based on severity.
- It chooses a source location from a node first, otherwise from explicit line/position data.
- Severity is mapped to GCC diagnostic kinds (`fatal`, `note`, `warning`, `error`), then emitted through the global diagnostic context.
- Scan errors terminate immediately via `exit(FATAL_EXIT_CODE)`.
- `a68_error_in_pragmat` emits an additional note pointing back to the enclosing construct.

## Dependencies
- Includes GCC diagnostic infrastructure and Algol68 frontend headers `a68.h` and `a68-pretty-print.h`.
- Depends on location helpers `a68_get_node_location` and `a68_get_line_location`.

## Integration points
- This is the frontend-wide reporting layer used by parser, scanner, and semantic code.
- It ensures Algol68 diagnostics participate in GCC's normal formatting, option tagging, and location reporting.

## Risks
- Incorrect location mapping would degrade diagnostics across the frontend.
- `a68_scan_error` exits immediately, so callers must use it only for unrecoverable scanner failures.
- The local severity enum is private to this file; future additions must stay synchronized with switch handling.

## Test/build signals
- Build signal is successful linkage against GCC diagnostics and Algol68 location helpers.
- Practical validation would be frontend tests that inspect warning/error locations and counts; no such tests are embedded here.
