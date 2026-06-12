# Research: sources/gcc/libbacktrace/print.c

## Purpose
Provides a convenience API that formats the current backtrace to a `FILE *`, mainly for diagnostics and crash reporting.

## Important APIs and Data Structures
- `backtrace_print` is the exported entry point.
- `print_callback` formats ordinary file/function/line frames.
- `print_syminfo_callback` handles frames where full source info is missing.
- `struct print_data` bundles the `backtrace_state` and destination stream.

## Control Flow
`backtrace_print` constructs `print_data` and invokes `backtrace_full` with `skip + 1` to hide the print wrapper itself. For each frame, `print_callback` prints file/line/function when available; otherwise it falls back to `backtrace_syminfo`, which may still emit a symbol-relative line. Errors are routed to stderr with the executable name when known.

## Dependencies
Depends on stdio formatting, `backtrace_full`, `backtrace_syminfo`, and the internal `state->filename` field.

## Integration Points
This is the highest-level user-facing helper in the selected libbacktrace files. It composes the lower-level frame walker and symbol resolver instead of owning any parsing logic itself.

## Risks
Formatting logic assumes callbacks are safe to run during error reporting, so reentrancy concerns remain if the process is already unstable. The fallback format uses placeholder `???` markers, which is useful but can hide whether debug info or symbol info failed specifically.

## Test/Build Signals
No dedicated test target appears in the listed files, so its behavior is indirectly covered when stack walking and symbol lookup are correct. Successful builds require the broader libbacktrace stack-walking path to be available.
