# Research: sources/distcc/src/traceenv.c

## Purpose
Configures distcc logging from environment variables, deciding log destination and verbosity before higher-level code starts emitting messages.

## Important APIs/data structures
- `dcc_set_trace_from_env()` is the only exported routine.
- It consults `DISTCC_LOG`, `UNCACHED_ERR_FD`, and `DISTCC_VERBOSE`.
- It wires output by calling `rs_add_logger(rs_logger_file, level, NULL, fd)`.

## Control flow
The function first enables the global trace ceiling at `RS_LOG_DEBUG`, then selects a destination fd. If `DISTCC_LOG` is set, it tries to open that file and raises the per-logger level to `INFO`; otherwise it uses `UNCACHED_ERR_FD` or stderr. If `DISTCC_VERBOSE=1`, it upgrades the per-logger level to `DEBUG`. If log-file opening failed, it reports that through the newly installed fallback logger.

## Dependencies
Uses the trace subsystem and `dcc_getenv_bool()` from `util.c`.

## Integration points
Called during client/daemon initialization so subsequent logs go to the right place. It is especially relevant for ccache integration through `UNCACHED_ERR_FD`.

## Risks
Logger configuration is additive, so repeated calls can stack multiple file loggers unless the caller manages lifecycle. Environment parsing is intentionally simple and trusts the provided fd number or path.

## Test/build signals
Practical signals are logs appearing in the requested file or fd and verbosity increasing when `DISTCC_VERBOSE` is set.
