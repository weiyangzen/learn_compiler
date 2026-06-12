# Research: sources/gcc/gcc/m2/mc-boot-ch/Gtermios.cc
## Purpose
This file is the main termios compatibility layer for GNU Modula-2. It wraps terminal attribute allocation, speed control, raw-mode setup, flag inspection/mutation, and control-character inspection/mutation behind a stable C ABI.

## Important APIs/Data Structures
The exported surface includes object lifetime (`termios_InitTermios`, `termios_KillTermios`), speed APIs (`cfget*`, `cfset*`, `cfsetspeed`), attribute I/O (`tcgetattr`, `tcsetattr`), mode helpers (`cfmakeraw`, `tcsendbreak`, `tcdrain`, `tcflush*`, `tcflow*`), and reflective setters/getters (`termios_GetFlag`, `termios_SetFlag`, `termios_GetChar`, `termios_SetChar`). Core local types are `ControlChar`, `Flag`, and the opaque `termios_TERMIOS` pointer that is actually a heap-allocated `struct termios`.

## Control Flow
The file first allocates/zeroes a `struct termios` wrapper. Most simple functions immediately forward to the host termios call. The reflective APIs switch over the local enums and conditionally map each enum value to a host macro such as `IGNBRK`, `B9600`, `ECHO`, or `VINTR`. Unsupported macros return `false` rather than failing the process. `SetFlag` delegates bit manipulation to `doSetUnset`.

## Dependencies
It depends on `config.h`, `system.h`, `gm2-libs-host.h`, `Gtermios.h`, and host `<termios.h>`. Feature macros such as `HAVE_TERMIOS_H`, `TERMIOS_NEEDS_XOPEN_SOURCE`, `HAVE_CFMAKERAW`, and platform-specific termios constants drive compilation.

## Integration Points
`Gtermios.h` exports the public enum space expected by generated Modula-2 code. The file is the bridge between those generated enum values and platform termios constants, so it is a key integration point for any module doing terminal I/O or raw-mode control.

## Risks
Portability is managed by many `#if defined(...)` branches, which means behavior silently degrades to `false` or `1` on unsupported platforms. The enum value `b240400` actually maps to `B230400`, so the public spelling is misleading. `cfsetspeed` calls `cfsetospeed` even after `cfsetispeed` fails, which preserves side effects but can obscure partial-failure behavior.

## Test/Build Signals
This file has strong build-time signaling: it is feature-macro heavy, uses `extern "C"`, and exposes `_M2_termios_init/_fini`. There are no tests or sanity checks here; successful compilation against the target termios implementation is the main signal.
