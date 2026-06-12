# Research: sources/ccache/src/ccache/execute.cpp
## Purpose
Runs the real compiler process, manages output redirection and signal/job behavior, and searches PATH for non-ccache executables.

## Important APIs/Data Structures
- `execute`, `execute_noreturn`, `find_non_ccache_executable`, and `find_executable_in_path`.
- POSIX path uses `posix_spawn`, `waitpid`, and `SignalHandlerBlocker`.
- Windows path uses `CreateProcess`, Job Objects, and fallback temp files for oversized command lines.

## Control Flow
- `execute` logs the command, wires stdout/stderr to provided file descriptors, blocks handled signals during spawn, stores `ctx.compiler_pid`, waits for completion, then clears the pid.
- On POSIX, it duplicates uncached stderr into `UNCACHED_ERR_FD` so subprocess layers like distcc can bypass cached stderr capture.
- Executable lookup scans path candidates, rejects self/ccache aliases via canonicalization, and optionally applies an extra filter predicate.

## Dependencies
- Depends on `Context`, `Config`, `SignalHandler`, temporary-file utilities, environment/path helpers, and OS-specific process APIs.

## Integration Points
- This file is the execution backbone of a cache miss or preprocessing path, and the executable search helpers support compiler discovery when ccache is masquerading.
- Signal handling is coordinated with `signalhandler.cpp` through the handled-signal list and blocker RAII.

## Risks
- Process-launch behavior is heavily platform-specific; job-object semantics, signal defaults, and `waitpid` handling must stay aligned with cleanup and termination expectations.
- `find_executable_in_path` assumes canonicalization succeeds for exclusion checks; odd symlink or permission cases can affect compiler resolution.
- Windows command-line spilling to a temp file changes argument passing behavior for long commands and must match compiler expectations.

## Test/Build Signals
- The file is dense with platform guards and OS API calls, so build coverage across Windows and POSIX matters.
- Comments and environment-variable plumbing indicate integration tests around masquerading, signal propagation, and uncached stderr are important.
