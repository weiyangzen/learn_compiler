# Research: sources/gcc/gcc/diagnostics/logging.cc

## Purpose
`logging.cc` implements a lightweight diagnostics-internal logger used for debugging subsystem behavior without depending on the pretty-printer machinery that may itself be under investigation.

## Important APIs/Data Structures
- `logging::logger` owns an `output_file` and an indentation depth counter.
- `logger::log_printf` emits a formatted line with current indentation.
- `logger::log_bool_return` standardizes logging of boolean-returning function exits.
- `emit_indent` and `emit_newline` are the low-level helpers used by the higher-level formatting methods.

## Control Flow
Construction stores the output file and initializes depth to zero. Each `log_printf` call emits indentation, formats the caller-provided message with `vfprintf`, and then appends a newline. `log_bool_return` is a thin wrapper that formats `true <- function` or `false <- function`. Depth changes are driven by RAII helpers declared in the header rather than inside this file.

## Dependencies
It depends on `diagnostics/logging.h` for declarations and `diagnostics/output-file.h` for file ownership. The rest is plain stdio/GCC runtime support.

## Integration Points
This implementation is consumed through `context::get_logger()` and logging macros such as `DIAGNOSTICS_LOG_SCOPE_PRINTF0`. For this subset, `html_builder::flush_to_file` and `html_sink::on_report_diagnostic` are examples of instrumentation points that rely on this logger.

## Risks
- Logging assumes the `output_file` wraps a valid `FILE*`; misuse elsewhere can turn debug instrumentation into I/O failures.
- Because it bypasses pretty-printer abstractions, formatting behavior is intentionally minimal and may diverge from user-visible output.
- There is no synchronization; concurrent use of the same logger would interleave lines.

## Test/Build Signals
There are no dedicated selftests in this file. Correctness is mainly signaled by successful compilation and by readable developer logs when instrumentation is enabled in diagnostic contexts.
