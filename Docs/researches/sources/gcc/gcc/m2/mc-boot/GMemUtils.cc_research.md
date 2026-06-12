# Research: sources/gcc/gcc/m2/mc-boot/GMemUtils.cc

## Purpose
`GMemUtils.cc` provides small runtime memory primitives for copying and zeroing arbitrary byte ranges without relying directly on libc `memcpy`/`memset`.

## Important APIs/Data Structures
It exports `MemUtils_MemCopy(void *from, unsigned int length, void *to)` and `MemUtils_MemZero(void *a, unsigned int length)`. There are no persistent data structures; both routines work by casting pointers to word-sized and byte-sized views.

## Control Flow
`MemUtils_MemCopy` first copies whole `unsigned int` words while enough bytes remain, then finishes with byte copies. `MemUtils_MemZero` similarly writes zeroed words and then zeroed bytes. `_M2_MemUtils_init` and `_M2_MemUtils_fini` are empty module hooks.

## Dependencies
The implementation only relies on the generated runtime scaffolding and `GSYSTEM.h`. There is no higher-level runtime dependency.

## Integration Points
This module is a low-level utility likely used by translated Modula-2 code or other runtime support when compiler-generated builtins are unavailable or intentionally abstracted away.

## Risks
`MemUtils_MemCopy` is not overlap-safe, so it behaves more like `memcpy` than `memmove`. More importantly, `MemUtils_MemZero` advances `unsigned int *pwa` with `pwa += sizeof(unsigned int)`, which scales by words rather than bytes and appears to skip too far on each iteration. That is a substantive correctness risk if the generated code is used as written.

## Test/Build Signals
There are no self-checks or assertions. The only build signals are the generated init/fini symbols; correctness would need targeted runtime tests for aligned and unaligned ranges, overlap cases, and partial-word zeroing.
