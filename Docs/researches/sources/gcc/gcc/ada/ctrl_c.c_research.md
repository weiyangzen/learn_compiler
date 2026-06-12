# Research: sources/gcc/gcc/ada/ctrl_c.c

## Purpose
Implements install/uninstall services for intercepting Ctrl-C in GNAT programs, with separate POSIX, Windows, VMS, and fallback behaviors.

## Important APIs/Data Structures
- `void __gnat_install_int_handler(void (*)(void))`
- `void __gnat_uninstall_int_handler(void)`
- POSIX state: global `void (*sigint_intercepted)(void)` and saved `struct sigaction original_act`.
- Windows state: same function pointer plus `SetConsoleCtrlHandler`.
- VMS-specific `dummy_handler` and external `__gnat_ctrl_c_handler`.

## Control Flow
- POSIX path installs `__gnat_int_handler` on first registration, preserving the original `SIGINT` action.
- The internal handler delegates to the Ada-supplied callback if present.
- VMS stores the real callback separately because condition handling and AST delivery require indirection.
- Windows registers a console control handler on first install, dispatches `CTRL_C_EVENT` and `CTRL_BREAK_EVENT`, and unregisters on uninstall.
- Unsupported targets compile to no-op stubs.

## Dependencies
- `signal.h` on POSIX/VMS.
- `windows.h` and `mingw32.h` on MinGW.
- GCC config headers outside runtime builds.

## Integration Points
- Used by Ada runtime/compiler code that needs predictable Ctrl-C interception without embedding platform-specific signal logic.
- VMS path explicitly cooperates with condition handling defined elsewhere (`init.c` comment reference).

## Risks
- Global mutable handler state is process-wide and not synchronized.
- Signal-handler restrictions apply on POSIX; Ada callbacks must remain safe in this context.
- VMS behavior is subtle and split across files, so changes can break asynchronous delivery.

## Test/Build Signals
- Best validated by platform-specific interactive tests: install handler, trigger Ctrl-C, verify callback and restoration.
- Build success on unsupported platforms only proves the stub path compiles, not that signal behavior is present.
