# Research: sources/ccache/src/ccache/util/logging.cpp
## Purpose
`logging.cpp` implements ccache’s global logging backend, supporting append-to-file logging, optional syslog output, and an in-memory debug log buffer that can be dumped later.

## Important APIs/Data Structures
Important global state includes `logfile_path`, `FileStream logfile`, `use_syslog`, `debug_log_buffer`, `debug_log_enabled`, and `log_mutex`. Important helpers are `format_prefix`, `write_log_entry`, `print_fatal_error_and_exit`, and the `BulkLogger` constructor/`log` method.

## Control Flow
`init()` chooses syslog or a real file, sets debug buffering, and marks the file descriptor close-on-exec. `log()` formats a prefix, grabs the process mutex, optionally takes a `FileLock` on the logfile descriptor, and appends to every enabled destination. `BulkLogger` acquires the same synchronization once and reuses the prefix across multiple messages. `dump_log()` writes the buffered debug log to a chosen path.

## Dependencies
It depends on `config.hpp`, file/path/string/time helpers, `filestream.hpp`, `filelock.hpp`, fmtlib, optional `<syslog.h>`, and OS process APIs such as `getpid`.

## Integration Points
All `LOG(...)` call sites across util and higher-level cache code flow through this module. `FileLock` integration ensures interprocess log append ordering, while `dump_log` provides a postmortem hook for debug sessions.

## Risks
Log write failures are treated as fatal and terminate the process, which is deliberate but operationally significant. Global mutable state means this module assumes a single logging configuration and careful initialization discipline.

## Test/Build Signals
Build signals include optional `HAVE_SYSLOG`, `HAVE_UNISTD_H`, and Linux-only includes. The use of file locking and prefix formatting means both single-message and bulk logging paths are worth runtime coverage.
