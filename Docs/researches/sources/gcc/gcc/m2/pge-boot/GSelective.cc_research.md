# Research: sources/gcc/gcc/m2/pge-boot/GSelective.cc

## Purpose
This file wraps host `select(2)`-style readiness APIs and related `timeval` and `fd_set` handling for Modula-2 code. It also exposes raw single-character file-descriptor I/O helpers.

## Important APIs/Data Structures
Key exports are `Selective_Select`, `Selective_InitTime`, `Selective_GetTime`, `Selective_SetTime`, `Selective_KillTime`, `Selective_InitSet`, `Selective_KillSet`, `Selective_FdZero`, `Selective_FdSet`, `Selective_FdClr`, `Selective_FdIsSet`, `Selective_GetTimeOfDay`, `Selective_MaxFdsPlusOne`, `Selective_WriteCharRaw`, and `Selective_ReadCharRaw`. The implementation directly uses host `struct timeval` and `fd_set`, allocating them with `malloc` and releasing them with `free`.

## Control Flow
When `HAVE_SELECT` is defined, each wrapper is a thin translation layer to the host call or macro. When it is not defined, the file compiles fallback stubs that return neutral values such as `0`, `NULL`, or `-1`, so the module still links but effectively disables readiness support.

## Dependencies
The file includes `config.h`, `system.h`, `ansidecl.h`, and `gm2-libs-host.h`. Runtime behavior depends on libc facilities like `select`, `gettimeofday`, `read`, `write`, `malloc`, and `free`.

## Integration Points
The companion header presents these host structs as opaque `void *` handles to Modula-2 callers. This module is the bridge between generated gm2 code and POSIX descriptor multiplexing.

## Risks
Allocation helpers do not check for `malloc` failure before dereferencing the returned pointer. The raw read/write wrappers ignore syscall return codes, and the non-`HAVE_SELECT` path silently degrades functionality instead of surfacing an explicit unsupported-platform error.

## Test/Build Signals
Preprocessor coverage is important because behavior changes materially with `HAVE_SELECT`. Build or runtime tests should exercise both allocation/deallocation paths and readiness checks with actual descriptors to catch ABI mismatches around `fd_set` and `timeval`.
