# Research: sources/cmake/Source/kwsys/ProcessUNIX.c

## Purpose
This file implements the Unix-side `kwsysProcess` runtime used by kwsys/CMake to launch subprocess pipelines, redirect standard streams, enforce timeouts, propagate interrupts, and report per-command exit status across POSIX-like systems.

## Important APIs/data structures
- `struct kwsysProcess_s`: central mutable state for configuration and one active execution. Key fields include `Commands`, `ForkPIDs`, `PipeReadEnds`, `PipeChildStd`, timeout fields, `ProcessResults`, `CommandExitCodes`, pipe redirection settings, and signal-handler coordination state.
- `kwsysProcessResults`: per-command result slot with `State`, `ExitException`, `ExitCode`, `ExitValue`, and a human-readable exception string.
- Public API surface from this source:
  - lifecycle/configuration: `kwsysProcess_New`, `Delete`, `SetCommand`, `AddCommand`, `SetTimeout`, `SetWorkingDirectory`, `SetPipeFile`, `SetPipeShared`, `SetPipeNative`, `GetOption`, `SetOption`
  - execution/wait: `Execute`, `WaitForData`, `WaitForExit`, `Disown`
  - control: `Interrupt`, `Kill`, `KillPID`, `ResetStartTime`
  - status queries: `GetState`, `GetExitException`, `GetExitCode`, `GetExitValue`, `GetErrorString`, `GetExceptionString`, and per-index variants
- Major helpers:
  - process lifecycle: `kwsysProcessInitialize`, `kwsysProcessCreate`, `kwsysProcessDestroy`, `kwsysProcessCleanup`
  - pipe setup: `kwsysProcessSetupOutputPipeFile`, `kwsysProcessSetupOutputPipeNative`, `kwsysProcessClosePipes`
  - timing: `kwsysProcessGetTimeoutTime`, `kwsysProcessGetTimeoutLeft`, `kwsysProcessTime*`
  - signal/global tracking: `kwsysProcessesAdd`, `kwsysProcessesRemove`, `kwsysProcessesSignalHandler`

## Control flow
Configuration APIs build an internal command list. In non-verbatim mode `AddCommand` deep-copies `argv`; in verbatim mode it delegates parsing to `kwsysSystem_Parse_CommandForUnix`, so the “command string” becomes a parsed `argv` before execution.

`kwsysProcess_Execute` is the entry point for a run. It validates that commands exist, allocates transient execution state with `kwsysProcessInitialize`, optionally changes the working directory, registers the process object with the global SIGCHLD/SIGINT/SIGTERM infrastructure when not detached, prepares stdin/stdout/stderr redirections, and constructs a pipeline one command at a time. For each stage it fills a `kwsysProcessCreateInformation`, possibly creates an inter-stage pipe, and calls `kwsysProcessCreate`.

`kwsysProcessCreate` creates an error-reporting pipe plus a process-group synchronization pipe, blocks SIGINT/SIGTERM during fork, forks (or double-forks for detached mode), remaps standard descriptors in the child, restores default signal handlers, optionally calls `setsid()` for `CreateProcessGroup`, and finally `execvp`s the requested command. If `execvp` fails, the child writes `strerror(errno)` to the error pipe and exits. The parent waits for that pipe to close successfully before considering the child started.

After startup, `WaitForData` and `WaitForExit` drive execution. On platforms with `select`, `kwsysProcessWaitForPipe` drains ready descriptors, distinguishes stdout/stderr from the dedicated signal pipe, converts timeout requests into an absolute deadline, and blocks in `select`. The signal pipe is written from the global signal handler on `SIGCHLD`, causing `kwsysProcessDestroy` to reap children with `waitpid(..., WNOHANG)` and collapse `CommandsLeft`. `WaitForExit` loops through `WaitForData` until all pipes close, then interprets `waitpid` status values into per-command exit states, exception categories, and the legacy overall `cp->State`.

Interruption and termination diverge by mode. `Interrupt` sends `SIGINT` to either each process group or the current process group. `Kill` closes the signal pipe, closes read ends in an OS-specific order, recursively kills each child tree via `kwsysProcessKill`, reaps them, and marks the run as killed. `Disown` is only valid for detached executing processes: it closes pipes, performs cleanup, and leaves the child process running.

## Dependencies
- kwsys headers: `Process.h`, `System.h`, plus `kwsysPrivate.h`.
- Standard/POSIX facilities: `fork`, `execvp`, `pipe`, `dup2`, `fcntl`, `open`, `close`, `read`, `write`, `waitpid`, `kill`, `sigaction`, `sigprocmask`, `gettimeofday` or `clock_gettime`, `getcwd`, `chdir`, and optionally `/proc` or `ps`.
- Compile-time feature switches:
  - disabled entirely on `_WIN32`, `__APPLE__`, and `__OpenBSD__`
  - `KWSYSPE_USE_SELECT`, `KWSYSPE_USE_SIGINFO`
  - `KWSYS_C_HAS_CLOCK_GETTIME_MONOTONIC`, `KWSYS_C_HAS_PTRDIFF_T`, `KWSYS_C_HAS_SSIZE_T`
  - platform-specific branches for VMS, BeOS, Cygwin, Solaris, Linux, Apple, etc.
- Uses `kwsysSystem_Parse_CommandForUnix` from `System.c` for verbatim command parsing.

## Integration points
- This file is the Unix implementation behind the public `Process.h` API and must stay behaviorally aligned with `ProcessWin32.c`.
- The per-index result arrays let callers inspect every stage of a pipeline, while the top-level getters mirror the last command for legacy compatibility.
- The `CreateProcessGroup` option is intentionally tied to later `Interrupt` behavior; on Unix it also creates a new session with `setsid()`.
- Recursive tree killing integrates with platform process discovery: `/proc` first, `ps` fallback.
- The signal handler coordinates with active `kwsysProcess` instances through a global registry and per-instance signal pipe rather than calling high-level process logic directly from signal context.

## Risks
- The global signal-handler registry and comments in `kwsysProcessesUpdate` explicitly note undefined behavior concerns for threaded apps using `sigprocmask`; this code assumes a process model that tolerates global signal coordination.
- Detached execution relies on a double-fork path and pipe-based PID handoff; integration bugs here would be subtle and platform-specific.
- The file contains many OS-specific branches, especially for kill-tree logic and signal semantics, so regressions can be easy to introduce on less-tested Unix variants.
- If grandchildren inherit output pipe write ends, `WaitForExit` may need the documented TODO around non-blocking draining after direct children terminate.
- Error handling is stringly typed through fixed-size buffers populated from `strerror`, so truncation is possible.

## Test/build signals
- The file is guarded to exclude Apple/OpenBSD, implying those platforms use another implementation or build path; portability expectations are already fragmented.
- Multiple comments mention observed platform-specific failures (`select` lying on Linux, Cygwin kill behavior, OS X pipe-close ordering), which are strong historical regression signals.
- Optional monotonic clock usage and `select` vs polling fallbacks indicate the build matrix is expected to exercise different timing backends.
- VMS, Cygwin, Linux `/proc`, and `ps` fallbacks show this code is validated primarily through broad system builds and integration tests rather than localized unit tests in the file itself.
