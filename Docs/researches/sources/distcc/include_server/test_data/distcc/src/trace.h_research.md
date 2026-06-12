# Research: sources/distcc/include_server/test_data/distcc/src/trace.h

## Purpose
Defines the reusable logging and tracing interface used by distcc and related code.

## Important APIs/Data Structures
- `rs_loglevel` enum and log flag constants `RS_LOG_PRIMASK`, `RS_LOG_NONAME`, `RS_LOG_NO_PROGRAM`, `RS_LOG_NO_PID`.
- Logger callback type `rs_logger_fn`.
- APIs for formatting, adding/removing loggers, setting level, and emitting messages.
- Vararg macros such as `rs_trace`, `rs_log_info`, `rs_log_warning`, `rs_log_error`, and `rs_log_crit`.
- Globals `rs_trace_level` and `rs_program_name`.

## Control Flow
The header configures statement-wrapper macros, defines logging levels, then exposes either GCC vararg macros or fallback functions depending on `HAVE_VARARG_MACROS`. Callers check `rs_trace_enabled()` before building expensive trace payloads.

## Dependencies
Includes `<stdarg.h>` and depends on `HAVE_VARARG_MACROS`, typically from `config.h`.

## Integration Points
`distcc.c` defines `rs_program_name` and uses `rs_trace`, `rs_log_info`, and `rs_log_crit`. `distcc.h` also relies on `rs_trace_enabled()` inside `dcc_trace_argv`.

## Risks
Behavior changes materially with compiler feature macros. A parser or code generator that does not model variadic macros correctly can miss most of the effective logging API.

## Test/Build Signals
This is a strong parser stress case: nested preprocessor conditionals, variadic macros, function prototypes with attributes, and mixed C/C++ compatibility patterns.
