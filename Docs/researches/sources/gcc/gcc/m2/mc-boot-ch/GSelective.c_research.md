# Research: sources/gcc/gcc/m2/mc-boot-ch/GSelective.c

## Purpose
Implements the C bridge behind a Modula-2 interface to `select`, `fd_set`, `timeval`, `gettimeofday`, and a small amount of raw byte I/O.

## Important APIs/Data Structures
Exports `Selective_Select`, `Selective_InitTime`, `Selective_GetTime`, `Selective_SetTime`, `Selective_KillTime`, `Selective_InitSet`, `Selective_KillSet`, `Selective_FdZero`, `Selective_FdSet`, `Selective_FdClr`, `Selective_FdIsSet`, `Selective_GetTimeOfDay`, `Selective_MaxFdsPlusOne`, `Selective_WriteCharRaw`, and `Selective_ReadCharRaw`. The main C data structures are `fd_set` and `struct timeval`, allocated and freed manually.

## Control Flow
The file is split by `#if defined(HAVE_SELECT)`. On supported hosts it allocates `timeval`/`fd_set` objects, forwards to libc macros or syscalls, and exposes simple helpers for max-fd and raw single-byte reads/writes. On unsupported hosts it compiles inert fallback stubs that return `0`, `-1`, or `NULL`, allowing the runtime to link without offering real readiness polling.

## Dependencies
Depends on `config.h`, `system.h`, `ansidecl.h`, and generated host feature headers through `gm2-libs-host.h`. At runtime it relies on `select`, `gettimeofday`, `read`, `write`, `malloc`, `free`, and the `FD_*` macros when available.

## Integration Points
This is the implementation side of the gm2 selective I/O/runtime support. It complements `termios.def` for terminal handling and is gated by the configure-time `HAVE_SELECT` probe emitted from `config-host`.

## Risks
Fallback stubs preserve buildability but can silently degrade functionality on unsupported hosts. The allocation API exposes ownership to callers, so leaks or double frees are possible. `Selective_ReadCharRaw` ignores short reads and errors, returning an uninitialized or stale byte on failure paths.

## Test/Build Signals
Build signals are successful compilation under both `HAVE_SELECT` and no-`HAVE_SELECT` configurations. Runtime validation should cover descriptor-set operations, timeout round-trips, `gettimeofday`, and error handling on EOF or interrupted raw reads.
