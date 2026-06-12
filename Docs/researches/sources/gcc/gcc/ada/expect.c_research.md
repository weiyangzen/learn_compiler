# Research: sources/gcc/gcc/ada/expect.c

## Purpose
Implements the low-level process, pipe, exec, wait, and poll primitives behind `GNAT.Expect`, with separate code paths for Windows, VMS, Unix, and unsupported systems.

## Important APIs/Data Structures
- `__gnat_waitpid`, `__gnat_pipe`, `__gnat_expect_fork`, `__gnat_expect_portable_execvp`, `__gnat_expect_poll`.
- Uses raw file-descriptor arrays and platform handles; no GNAT-specific container types.
- Unix path references external runtime state `__gnat_in_child_after_fork`.
- VMS path uses mailbox channels and a local `io_status_block`.

## Control Flow
- Windows: `OpenProcess` waits on a PID, `CreatePipe` builds pipe endpoints, spawning uses `__gnat_portable_no_block_spawn`, and polling loops with `PeekNamedPipe` plus backoff sleeps.
- VMS: relies on `waitpid`, `pipe`, `execv`, and mailbox-specific `SYS$ASSIGN`/`SYS$QIOW` polling.
- Unix: `waitpid` normalizes exit/signal/stop status, `fork` marks child state, `execv` runs fully qualified commands, and `select` polls readable/error sets. HP-UX adds PTY close detection.
- Fallback targets return failure or inert values.

## Dependencies
- `adaint.h`, process and wait headers, `unistd.h`, `string.h`, `sys/time.h`, Windows headers, or VMS system headers depending on target.
- Target macros define the active implementation branch.

## Integration Points
- Direct runtime backend for Ada `GNAT.Expect`.
- On Windows it depends on `__gnat_win32_remove_handle` and portable spawn helpers from elsewhere in the runtime.
- Unix child-path interaction with `__gnat_in_child_after_fork` is important for post-fork runtime hygiene.

## Risks
- Highly OS-specific and concurrency-sensitive; polling semantics, dead-process detection, and wait status normalization can diverge subtly.
- Windows polling is manual and timing-dependent.
- Unsupported platforms compile but intentionally do not provide real functionality.

## Test/Build Signals
- Built as `expect.o` in the Ada makefile.
- High-value tests are end-to-end spawn/pipe/read/write/wait scenarios on each supported OS family, including dead-child detection and infinite-timeout polling.
