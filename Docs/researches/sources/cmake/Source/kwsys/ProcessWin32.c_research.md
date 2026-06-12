# Research: sources/cmake/Source/kwsys/ProcessWin32.c

## Purpose
This file implements the Windows `kwsysProcess` backend. It launches one or more child commands as a pipeline, translates command arguments into Windows command-line form, manages stdout/stderr collection with helper threads, enforces timeouts, supports Ctrl-Break interruption for process groups, and kills descendant trees when needed.

## Important APIs/data structures
- `struct kwsysProcess_s`: Windows process controller with persistent configuration (`Commands`, `WorkingDirectory`, pipe-sharing/native-file options, process-group flags) plus per-execution state (`ProcessInformation`, `ProcessEvents`, timeout data, pipe-thread coordination, results).
- `kwsysProcessPipeSync`: per-thread semaphores `Ready`, `Go`, `Reset` plus thread handle.
- `kwsysProcessPipeData`: per-pipe state for reader/waker thread pairs, read/write handles, `DataBuffer`, `DataLength`, and a `Closed` flag.
- `kwsysProcessResults`: per-command result slot with Win32 `ExitCode` and normalized `ExitException`/`ExitValue`.
- Public APIs mirror the Unix backend: configuration, execution, waiting, control, and status getters.
- Major helpers:
  - startup/cleanup: `kwsysProcessInitialize`, `kwsysProcessCreate`, `kwsysProcessDestroy`, `kwsysProcessCleanup`
  - thread loop helpers: `kwsysProcessPipeThreadRead`, `kwsysProcessPipeThreadReadPipe`, `kwsysProcessPipeThreadWake`, `kwsysProcessPipeThreadWakePipe`, `kwsysProcessDisablePipeThreads`
  - time conversion helpers on `LARGE_INTEGER`
  - process-tree enumeration and termination: `kwsysProcess_List_*`, `kwsysProcessKillTree`
  - global Ctrl handling: `kwsysProcessesInitialize`, `kwsysProcessesAdd`, `kwsysProcessesRemove`, `kwsysCtrlHandler`

## Control flow
Configuration is front-loaded. `SetCommand`/`AddCommand` maintain a `wchar_t** Commands` array, one full command line per pipeline stage. In verbatim mode the first string is passed through unchanged after UTF-16 conversion. In normal mode `AddCommand` quotes and escapes each argument so `CreateProcessW` receives a command line that `CommandLineToArgvW`-style parsers will decode correctly.

`kwsysProcess_New` is unusually heavy: it initializes the global Ctrl-handler infrastructure, allocates the controller, creates semaphores, and spawns a reader thread plus a wakeup thread for stdout and stderr. Those threads persist across executions and are synchronized per run with semaphores rather than recreated.

`kwsysProcess_Execute` initializes per-run state, snapshots/restores the current directory if needed, configures stdin/stdout/stderr using files, shared standard handles, native handles, or internal pipes, then creates each child suspended via `kwsysProcessCreate`. For intermediate pipeline stages it creates anonymous pipes between children. `kwsysProcessCreate` duplicates inheritable standard handles, calls `CreateProcessW` with `CREATE_SUSPENDED` and optional `CREATE_NEW_PROCESS_GROUP`, registers the new process in the global Ctrl-handler registry, and returns handles for later wait operations. Once all stages exist, `Execute` resumes every main thread, signals the pipe helper threads that a process is running, and marks the controller as executing.

Data collection is event-driven through helper threads. Reader threads block in `ReadFile` on stdout/stderr pipes, copy chunks into per-pipe buffers, then acquire `SharedIndexMutex` and signal `Full` so the main thread can consume the chunk. Wake threads exist solely to force blocked readers to wake during shutdown/disown by writing a byte into the pipe when needed. `WaitForData` waits on `Full` plus all active child process handles in `ProcessEvents`. A `Full` wake means either data are ready or a pipe closed. A process-handle wake triggers `kwsysProcessDestroy`, which records exit code, removes the process from the global registry, closes its handle, and once all children are gone closes write handles so readers see EOF.

`WaitForExit` loops through `WaitForData`, waits for all pipe helper threads to reset, then interprets each exit code. NT-style exception codes (`0xC...`) are mapped to kwsys exception categories by `kwsysProcessSetExitExceptionByIndex`; ordinary exit codes become `Exited` results. `Interrupt` uses `GenerateConsoleCtrlEvent(CTRL_BREAK_EVENT, groupId)` for new process groups or group `0` for the current console group. `Kill` disables pipe threads and recursively terminates the process tree with `kwsysProcessKillTree`, which enumerates processes through Toolhelp32 or the NT4 `ZwQuerySystemInformation` fallback.

## Dependencies
- kwsys headers: `Process.h`, `Encoding.h`, `kwsysPrivate.h`.
- Win32 APIs from `windows.h`: `CreateProcessW`, `CreatePipe`, `DuplicateHandle`, `CreateThread`, `CreateSemaphore`, `WaitForMultipleObjects`, `GenerateConsoleCtrlEvent`, `FormatMessageW`, `OpenProcess`, `TerminateProcess`, `Toolhelp32`, `GetVersionEx`, `GetCurrentDirectoryW`, `SetCurrentDirectoryW`, and others.
- Encoding helpers from kwsys are required for UTF-8/UTF-16 conversion and path handling.
- Runtime version probing chooses legacy NT4 enumeration vs Toolhelp snapshot code.

## Integration points
- This source is the Windows half of the shared `Process.h` contract, so behavior such as per-stage result reporting, `MergeOutput`, `Verbatim`, `Detach`, and process-group interrupt semantics must remain API-compatible with Unix even though the underlying mechanisms differ.
- `Encoding.h` integration is critical because command lines, working directories, and formatted system error strings all cross UTF-8/UTF-16 boundaries.
- The global Ctrl handler prevents orphaned subprocesses when the parent receives Ctrl+C/Break; that behavior is broader than a single `kwsysProcess` instance and affects all active process launches in the process.
- Process-tree killing depends on runtime process enumeration APIs, which means behavior changes with platform generation.

## Risks
- The implementation is concurrency-heavy: reader and wakeup threads, semaphores, shared indices, and the global Ctrl-handler critical section all need to stay consistent. Race conditions here would surface as deadlocks or stuck waits.
- Command-line quoting is hand-implemented; regressions would be argument-shape dependent and could mis-handle spaces, quotes, or trailing backslashes.
- The code relies on console semantics for interruption. `GenerateConsoleCtrlEvent` only works for console processes/groups, so non-console children may observe different behavior.
- `kwsysProcessKillTree` uses process snapshots/NT queries and recursive termination, which can race with short-lived descendants or fail under permission constraints.
- `WaitForExit` comments acknowledge a grandchild-inherited-pipe case that still needs more sophisticated nonblocking draining.

## Test/build signals
- The source contains explicit compatibility paths for NT4 vs newer Windows and deprecated `GetVersionEx`, which signals long-lived compatibility requirements and likely limited direct unit coverage.
- Extensive debug macro hooks (`KWSYSPE_DEBUG`) and specialized thread-reset logic suggest this code is usually validated through integration tests that exercise real child processes and pipes.
- The use of UTF-16 APIs everywhere is a strong build/runtime signal that Unicode path and argument handling is considered part of the supported contract.
- The existence of dedicated Ctrl-handler and process-tree cleanup paths indicates interactive cancellation and orphan-prevention are important behavioral expectations in higher-level CMake workflows.
