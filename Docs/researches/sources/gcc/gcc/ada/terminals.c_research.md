# Research: sources/gcc/gcc/ada/terminals.c

## Purpose
This file implements GNAT terminal/process-control support for pseudo-terminal based subprocess interaction. It exposes a uniform `__gnat_*` API across unsupported targets, Windows console/process handling, and Unix PTY-based execution.

## Important APIs/data structures
- Core exported routines include `__gnat_setup_communication`, `__gnat_setup_parent_communication`, `__gnat_setup_child_communication`, `__gnat_interrupt_process`, `__gnat_terminate_process`, `__gnat_tty_waitpid`, and `__gnat_tty_supported`.
- Windows uses `struct TTY_Process` to hold `PROCESS_INFORMATION`, pipe handles, and a `usePipe` mode flag.
- Unix uses `pty_desc` to track master/slave PTY fds, slave device name, and child pid.
- Helper routines such as `allocate_pty_desc`, `child_setup_tty`, `nt_spawnve`, and `send_signal_via_characters` do the platform-specific heavy lifting.

## Control flow
- Unsupported targets compile to stubs that report failure or null handles.
- Windows path: allocate process state, optionally create ordinary or named pipes, build a Windows command line with careful quoting, spawn via `CreateProcess`, then control children through console events, `TerminateProcess`, and handle polling.
- Unix path: allocate a PTY using `getpt`, `openpty`, or clone devices, configure tty modes, `fork`/`exec` with the slave end as stdin/stdout/stderr, and signal the child or process group using PTY control characters or `kill`.
- TTY resize on Unix updates `TIOCSWINSZ` and optionally sends `SIGWINCH`.

## Dependencies
- Windows branch depends on `windows.h`, `winternl.h`, `io.h`, PE header parsing, console/window APIs, and `explaunch.exe` for non-pipe mode.
- Unix branch depends on `termios`, `ioctl`, PTY-related libc/system interfaces, `openpty` or clone devices, `waitpid`, and signal APIs.
- Platform selection is entirely macro-driven and sensitive to host OS capabilities.

## Integration points
- Built as `terminals.o` in the Ada GCC-interface makefile and linked into the Ada runtime via `Makefile.rtl`.
- Serves Ada facilities that need interactive subprocess communication, terminal reset, process interruption, and terminal size propagation.
- On Windows the code assumes an external helper `explaunch.exe` is discoverable for one communication mode.

## Risks
- The Windows implementation is operationally complex: command-line quoting, GUI-vs-console detection, console focus tricks, and named-pipe coordination are all failure-prone.
- The Unix implementation contains a probable logic bug in `__gnat_new_tty`: it calls `child_setup_tty` only when `allocate_pty_desc` returns nonzero.
- PTY handling and signal delivery are notoriously platform-sensitive; small ABI or kernel changes can break interactive behavior.
- Several failure paths emit diagnostics to stderr directly rather than returning rich structured errors.

## Test/build signals
- The Ada makefile builds `terminals.o` explicitly.
- No local tests are present; meaningful coverage would require end-to-end subprocess/PTY tests on each supported platform family.
- The unsupported-target stub layer is itself a compatibility signal: callers are expected to probe `__gnat_tty_supported()` before relying on full behavior.
