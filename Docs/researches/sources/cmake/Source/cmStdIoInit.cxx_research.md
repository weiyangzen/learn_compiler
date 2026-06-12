# Research: sources/cmake/Source/cmStdIoInit.cxx
## Purpose
Initializes process-wide stdio streams so descriptors exist, locales are configured, and standard stream metadata objects are globally available.

## Important APIs/Data Structures
`InitStdPipe` ensures missing stdin/stdout/stderr endpoints are rebound to `NUL` or `/dev/null`. `Globals` owns `std::ios::Init`, the repaired stdio pipes, and the `IStream`/`OStream` singletons returned by `In()`, `Out()`, and `Err()`.

## Control Flow
The singleton constructor first ensures descriptors 0, 1, and 2 are open, then selects an appropriate `LC_CTYPE` locale. Windows forces UTF-8 and installs a console control handler that destroys stream metadata before process termination; non-Windows uses the user's locale and tries a UTF-8 fallback if the locale is `C` or `POSIX`.

## Dependencies
Depends on locale and stdio C/C++ runtime headers, platform-specific fd/handle APIs, `cmStdIoStream`, and `cm_fileno.hxx`.

## Integration Points
This file underpins `cmStdIo::Init`, `cmStdIo::Console`, and all callers using `cm::StdIo::In/Out/Err`. It is effectively the global bootstrap for terminal-aware I/O in this subsystem.

## Risks
Failure to open the null device aborts the process. Locale changes and the Windows control handler are process-wide side effects, so they can interact with other libraries or early-startup code.

## Test/Build Signals
Good signals include successful startup with redirected or closed standard descriptors, locale-sensitive Unicode output, and Windows shutdown paths restoring stream state cleanly.
