# Research: sources/gcc/gcc/m2/mc-boot/Gtermios.h

## Purpose
termios.def provides a procedural interface to termios. In practice, this file contributes one narrow piece of the GNU Modula-2 bootstrap compiler or runtime rather than standing alone.

## Important APIs/Data Structures
Exports include `termios_InitTermios`, `termios_KillTermios`, `termios_cfgetospeed`, `termios_cfgetispeed`, `termios_cfsetospeed`, `termios_cfsetispeed`, `termios_cfsetspeed`, `termios_tcgetattr`, `termios_tcsnow`, `termios_tcsdrain`. Key data-shape declarations include `typedef void (*PROC_t) (void);`; `typedef struct { PROC_t proc; } PROC;`; `typedef void *termios_TERMIOS;`.

## Control Flow
This header is declarative. It exposes a stateful termios wrapper API whose runtime sequence is expected to be allocate-or-bind, perform `tc*` or `cf*` operations, then inspect or mutate control characters and flags before releasing the wrapper.

## Dependencies
C/C++ dependencies are visible through `config.h`, `system.h`, `stdbool.h`, `GSYSTEM.h`.

## Integration Points
It also serves as runtime support that generated or bootstrap code can call without depending directly on platform C library details.

## Risks
Platform wrapper declarations can drift from the host ABI, especially around enum values, file metadata widths, and terminal-control constants.

## Test/Build Signals
The file is generated, so a successful build depends on the mc bootstrap generator and the checked-in generated artifact staying in sync. There are no self-contained tests in this file; the strongest local signal is whether downstream modules compile cleanly against the declared interface. Build sensitivity is visible through headers such as `config.h`, `system.h`, `stdbool.h`, `GSYSTEM.h`.
