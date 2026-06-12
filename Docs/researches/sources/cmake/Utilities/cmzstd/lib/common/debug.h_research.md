# Research: sources/cmake/Utilities/cmzstd/lib/common/debug.h

## Purpose

`debug.h` defines Zstandard's lightweight debugging interface: compile-time static assertions, optional runtime assertions, and gated logging macros whose behavior depends on the configured debug level.

## Important APIs and Data Structures

Key interfaces are `DEBUG_STATIC_ASSERT(c)`, the `DEBUGLEVEL` defaulting logic, optional `assert()` enablement, `RAWLOG(level, ...)`, `DEBUGLOG(level, ...)`, and the external declaration of `g_debuglevel` when runtime logging is active.

## Control Flow

The file's main logic is compile-time selection by `DEBUGLEVEL`. At level 0 it disables runtime checks and turns the logging macros into no-ops. At level 1 it enables assertions but not tracing. At level 2 and above it includes I/O support, declares `g_debuglevel`, and expands `RAWLOG`/`DEBUGLOG` into `if (l <= g_debuglevel)` guarded printing through `ZSTD_DEBUG_PRINT`, with file and line context added by `DEBUGLOG`.

## Dependencies

Depending on the chosen debug level, the header includes `zstd_deps.h` with assert or I/O support requested. It also assumes `ZSTD_DEBUG_PRINT` is provided by that dependency layer.

## Integration Points

This header is used pervasively in the Zstandard common code. `bitstream.h` and `error_private.h` use assertions and logging macros, while `debug.c` provides the storage definition for `g_debuglevel`. The interface lets performance-critical code compile away almost all debug overhead in release builds.

## Risks

Because debug behavior disappears behind macros, code can accidentally rely on side effects that only exist in debug builds if the logging macros are misused. The global `g_debuglevel` is explicitly not thread-safe, so runtime verbosity changes are diagnostic only. Variadic-macro portability is another subtle area, though the file keeps its macro bodies simple.

## Test/Build Signals

Useful signals are builds with multiple `DEBUGLEVEL` values, assertion-failure coverage in debug builds, and trace-output checks showing that `g_debuglevel` dynamically suppresses or enables messages at the expected thresholds.
