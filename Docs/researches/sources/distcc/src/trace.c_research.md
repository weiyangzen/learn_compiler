# Research: sources/distcc/src/trace.c

## Purpose
Implements distcc’s reusable logging layer, including logger registration, severity filtering, message formatting, stderr/syslog sinks, and the compact job-summary string used by the daemon.

## Important APIs/data structures
- `struct rs_logger_list` stores a logger callback plus private pointer/int payloads.
- Logger management: `rs_add_logger()`, `rs_remove_logger()`, `rs_remove_all_loggers()`.
- Severity control: `rs_trace_set_level()` and `rs_loglevel_from_name()`.
- Logging core: `rs_log0()`, `rs_log0_nofn()`, and internal `rs_log_va()`.
- Sink implementations: `rs_logger_file()` and `rs_logger_syslog()`.
- Job-summary helpers: `dcc_job_summary_clear()`, `dcc_job_summary_append()`, `dcc_job_summary()`.
- `dcc_log_signal_termination()` provides a signal-safe emergency message path.

## Control flow
The first logging call lazily installs a default stderr logger if none exist. `rs_log_va()` checks the requested level against global trace level and each registered logger’s max level, copies the `va_list`, and dispatches to each sink. `rs_format_msg()` assembles program/pid/function/severity prefixes. File logging writes a newline-terminated buffer directly to the target fd.

## Dependencies
Depends on `snprintf` compatibility functions and `va_copy.h` for portable `va_list` duplication. Many other distcc modules depend on this file rather than the reverse.

## Integration points
This is infrastructure for almost the entire source subset. `traceenv.c` configures it from environment variables, `serve.c` temporarily adds a compiler-log sink, and most modules use the macros from `trace.h` that resolve into these functions.

## Risks
Global logger state is process-wide and not synchronized, so thread safety is limited. The fixed-size job summary buffer truncates silently once full. Logger callbacks are not signal-safe, so `dcc_log_signal_termination()` bypasses them and writes directly to stderr.

## Test/build signals
Good signals are correctly filtered log output, clean logger add/remove behavior, and readable daemon job summaries. Build success across platforms also validates the `va_copy` portability path.
