# Research: sources/cmake/Utilities/cmlibuv/src/unix/process.c

## Purpose
Implements Unix child-process spawning, stdio plumbing, exit reaping, and process signaling for libuv.

## Important APIs/Data Structures
- Public-facing APIs: `uv_spawn`, `uv_process_kill`, `uv_kill`.
- Internal lifecycle hooks: `uv__process_init`, `uv__wait_children`, `uv__process_close`.
- Internal spawn helpers include stdio setup (`uv__process_init_stdio`, `uv__process_open_stream`, `uv__process_child_init`), fork/exec handshake (`uv__spawn_and_init_child`), and macOS `posix_spawn` fast path helpers.
- Uses `uv_process_t`, loop `process_handles`, and the internal `child_watcher` signal handle on SIGCHLD-based platforms.

## Control Flow
- Loop init either installs an internal SIGCHLD watcher or zeroes child-watcher state for kqueue-based child monitoring.
- `uv_spawn()` initializes the process handle, prepares or allocates stdio fd pairs, starts child watching if needed, spawns the child, and then opens the parent ends of any requested stdio pipes as libuv streams.
- The fork/exec path creates a close-on-exec pipe so the parent can distinguish successful `exec` from pre-exec failure, takes the loop `cloexec_lock`, forks, initializes the child environment and stdio, and reads the handshake result in the parent.
- On Apple, a `posix_spawn` path attempts to avoid fork overhead, including explicit PATH resolution because `posix_spawnp` is considered unreliable there.
- `uv__wait_children()` walks active process handles, calls `waitpid`, moves exited children into a pending queue, stops the handles, and finally invokes `exit_cb` with decoded exit status and signal.

## Dependencies
- Unix process APIs: `fork`, `execvp`/`execvpe`, `waitpid`, `kill`, `setsid`, `setuid`, `setgid`, `setgroups`, `dup2`, `fcntl`, `poll`.
- Shared libuv stream, signal, queue, and lock primitives.
- Optional platform APIs: Apple `posix_spawn*`, CPU affinity APIs on Linux/FreeBSD, z/OS zombie-check workaround in `uv_kill()`.

## Integration Points
- Uses `pipe.c`/`tcp.c` socketpair and stream adoption paths to expose spawned child stdio as libuv handles.
- Depends on `signal.c` for SIGCHLD delivery on many Unix targets.
- Higher-level process APIs in libuv and consumers such as Node/CMake rely on this file for all Unix subprocess behavior.

## Risks
- Spawn semantics vary meaningfully by platform branch, especially Apple `posix_spawn`, kqueue child notifications, and z/OS `execvpe` behavior.
- The child setup path is very sensitive to fd ordering, privilege dropping, signal masks, and close-on-exec races; subtle regressions can be catastrophic.
- Error handling deliberately preserves some partially initialized state so children can still be reaped, which can surprise callers expecting all-or-nothing semantics.

## Test/Build Signals
- The extensive platform ifdefs and handshake pipe show this is one of the most cross-platform-sensitive Unix files in libuv.
- Assertions around wait/reap bookkeeping and comments about Node compatibility indicate historical behavioral constraints.
- Validation should include failed exec, detached children, inherited vs created stdio, cwd/env overrides, cpumask paths, and signal-based termination.
