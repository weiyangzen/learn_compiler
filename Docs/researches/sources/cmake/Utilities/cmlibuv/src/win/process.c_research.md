# Research: sources/cmake/Utilities/cmlibuv/src/win/process.c

## Purpose
This file implements the Windows `uv_process_t` backend: process handle initialization, command-line and environment block construction, executable path resolution, child creation via `CreateProcessW`, exit notification wiring, and Windows-specific kill semantics. It also owns the global job object used to ensure non-detached children die with the parent process.

## Important APIs/data structures
- `uv_process_t`: stores the process HANDLE, pid, exit callback, exit signal, wait registration handle, and the embedded `exit_req`.
- `env_var_t` and `required_vars[]`: define Windows environment variables that must be preserved or synthesized when building the child environment.
- `uv_global_job_handle_` plus `uv_global_job_handle_init_guard_`: singleton job object configured with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`.
- `make_program_args()`: converts UTF-8 argv into a single UTF-16 command line, optionally using Windows quoting/escaping rules.
- `make_program_env()`: turns `char** env_block` into a sorted UTF-16 double-NUL-terminated block and fills in required variables from the parent environment.
- `search_path()`, `search_path_join_test()`, `path_search_walk_ext()`, `find_path()`: emulate Windows executable lookup behavior using `PATH`, `cwd`, and PATHEXT-like extension probing.
- `uv_spawn()`, `uv_process_kill()`, `uv_kill()`, `uv__kill()`: public/process-facing entry points.

## Control flow
- `uv__process_init()` initializes a `UV_PROCESS` handle and prepares `handle->exit_req` with `UV_PROCESS_EXIT`.
- `uv_spawn()` validates options, converts the file/cwd/env/args into UTF-16, optionally shortens a long cwd, resolves `PATH`, creates stdio state through `uv__stdio_create()`, and resolves the executable path with `search_path()`.
- It then fills `STARTUPINFOW`, computes `process_flags` from hide/detach/cpumask options, and calls `CreateProcessW`.
- After successful creation, it optionally applies a process affinity mask, assigns non-detached children to the global job object, resumes suspended children, updates IPC pipe peer pids, and registers `RegisterWaitForSingleObject()` so child exit is reported asynchronously.
- The thread-pool callback `exit_wait_callback()` only marks `exit_cb_pending` and posts `handle->exit_req` into the loop completion port.
- On the loop thread, `uv__process_proc_exit()` unregisters the wait handle, stops the handle, retrieves the exit code, and invokes `exit_cb` unless the handle is already closing.
- `uv__process_close()` cancels the registered wait and defers final close to `uv__process_endgame()`, which closes the process HANDLE and finalizes the handle.
- `uv__kill()` implements Windows signal emulation. `SIGTERM`, `SIGKILL`, `SIGINT`, and `SIGQUIT` terminate via `TerminateProcess`; signal `0` acts as a liveness probe. `SIGQUIT` additionally attempts a WER-style minidump write before termination.

## Dependencies
- Internal libuv pieces: `internal.h`, `handle-inl.h`, `req-inl.h`, `uv__stdio_create()`, `uv__stdio_destroy()`, `uv__handle_start()`, `uv__want_endgame()`, `uv_translate_sys_error()`, UTF-8/UTF-16 conversion helpers, and completion-port posting macros.
- Win32 APIs: `CreateProcessW`, `RegisterWaitForSingleObject`, `UnregisterWaitEx`, job object APIs, affinity APIs, registry APIs, dump-writing APIs from `dbghelp`, and path/environment APIs.
- Windows CRT and shell helpers: `_wcsrev`, `_snwprintf_s`, `GetShortPathNameW`, `SHGetKnownFolderPath`, `GetModuleBaseNameW`.

## Integration points
- Called by the public libuv process API on Windows through `uv_spawn`, `uv_process_kill`, and `uv_kill`.
- Integrates with loop completion processing by posting `handle->exit_req` to the IOCP and expecting loop-side dispatch code to route `UV_PROCESS_EXIT` to `uv__process_proc_exit()`.
- Depends on the stdio layer to produce inheritable child handles and on pipe IPC setup to annotate remote child pids.
- Shares the signal namespace with the rest of libuv only loosely: `exit_signal` is a recorded emulation value, not a real Windows signal delivery mechanism.

## Risks
- Windows argument quoting is subtle; any divergence in `make_program_args()` from `CommandLineToArgvW` semantics can break children with embedded quotes or backslashes.
- `make_program_env()` has an acknowledged race around inherited required-variable lookups if the parent environment changes mid-build.
- `AssignProcessToJobObject()` intentionally swallows `ERROR_ACCESS_DENIED` in some job-control cases, so kill-on-parent-exit is best effort.
- `uv__kill()` maps several Unix-like signals to unconditional termination, which is behaviorally narrower than POSIX signaling.
- The dump-generation path for `SIGQUIT` interacts with registry state, filesystem permissions, and `dbghelp`; failures are mostly silent fallbacks.

## Test/build signals
- Build signals: Windows-only source using `dbghelp.h`, `shlobj.h`, `psapi.h`, and libuv internal helpers; successful compilation depends on those SDK pieces being present.
- Behavioral signals worth testing are command-line quoting, environment block synthesis, detached vs non-detached child lifetime, cpumask handling, exit callback delivery, and `uv_kill(..., 0)` liveness checks.
- The `#if 1` block disabling libuv's reserved stdio payload for CMake is an explicit local integration signal: this copy intentionally omits fd-passing support for descriptors `>= 3`.
