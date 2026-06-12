# Research: sources/gcc/gcc/m2/gm2-libs-ch/termios.c

## Purpose
Wraps POSIX `termios` structures, flags, and control characters behind a stable GNU Modula-2 C interface.

## Important APIs/Data Structures
- Primary data structures: host `struct termios`, plus local `ControlChar` and `Flag` enums that model the Modula-2 view of terminal state.
- System-call wrappers: `termios_tcgetattr`, `termios_tcsetattr`, `termios_cfgetospeed`, `termios_cfsetispeed`, `termios_tcsendbreak`, `termios_tcdrain`, and flow/flush helpers.
- Translation helpers: `termios_GetFlag`, `termios_SetFlag`, `termios_GetChar`, and `termios_SetChar`.

## Control Flow
The file allocates/free `struct termios` objects, forwards speed and attribute syscalls directly to libc, and then implements large switch statements that translate Modula-2 enums into host `termios` bitfields or control-character indices. Unsupported flags and characters are reported by returning `false` rather than fabricating values.

## Dependencies
Direct textual dependencies come from: config.h, system.h, gm2-libs-host.h, Gtermios.h.

## Integration Points
The file lives in `gm2-libs-ch`, the C helper layer that backs higher-level Modula-2 library modules through exported C entry points and registration hooks. Higher-level Modula-2 modules call into these wrappers through generated foreign-function bindings or hand-written definition modules.

## Risks
Portability is dominated by `#if defined(...)` branches. Unsupported flags simply return `false`, so callers must check capability results or they may assume a terminal feature changed when it did not.

## Test/Build Signals
Build signals include successful compilation of the wrapper plus correct registration or initialization through runtime hook symbols such as _M2_termios_init, _M2_termios_fini. There are no file-local tests; validation comes from library/runtime integration tests and from exercising the wrapped host functionality.
