# Research: sources/distcc/src/trace.h

## Purpose
Defines the public logging API, severity enum, logger callback type, and convenience macros used throughout distcc.

## Important APIs/data structures
- `rs_loglevel` mirrors syslog-style severities.
- Bit flags such as `RS_LOG_NONAME`, `RS_LOG_NO_PROGRAM`, and `RS_LOG_NO_PID` control formatting.
- `rs_logger_fn` is the sink callback signature.
- Function declarations cover logger registration, formatting, sink implementations, and non-macro fallbacks.
- Macros like `rs_trace`, `rs_log_error`, and `rs_log_info` inject `__FUNCTION__` when vararg macros are available.

## Control flow
The header’s main logic is preprocessor-based: it chooses macro-backed logging or plain-function fallbacks depending on compiler capabilities, and it defines `rs_trace_enabled()` based on compile-time trace support.

## Dependencies
Requires `<stdarg.h>` and a wider build environment that defines `HAVE_VARARG_MACROS` and `rs_program_name` somewhere in the program.

## Integration points
Every source file in this subset that emits logs includes this header. It is the public face of `trace.c`.

## Risks
Because the API mixes macros and functions, behavioral differences across compilers are possible. The program must define `rs_program_name` exactly once or linking fails. Macro expansion also means logging sites capture function names only when compiler support is present.

## Test/build signals
Compiler acceptance of the vararg macros and formatted attribute checks are key build signals. Consistent log prefixes across modules are the main runtime signal.
