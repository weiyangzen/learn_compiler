# Research: sources/gcc/gcc/m2/mc-boot-ch/GSYSTEM.h

## Purpose
Generated C header that declares low-level `SYSTEM` runtime helpers for set shifting and rotation in mc-generated code.

## Important APIs/Data Structures
Defines the generic `PROC` wrapper type if absent, exposes constants `SYSTEM_BITSPERBYTE` and `SYSTEM_BYTESPERWORD`, and declares six core routines: `SYSTEM_ShiftVal`, `SYSTEM_ShiftLeft`, `SYSTEM_ShiftRight`, `SYSTEM_RotateVal`, `SYSTEM_RotateLeft`, and `SYSTEM_RotateRight`. Their signatures operate on multiword unsigned-int buffers plus set size and shift/rotate counts.

## Control Flow
The header contains no executable flow. The declared API suggests two execution modes: signed count entry points (`ShiftVal`, `RotateVal`) that interpret direction from the count, and explicit left/right variants that operate on multiword sets.

## Dependencies
Depends on `config.h`, `system.h`, C/C++ linkage guards, and a matching implementation compiled elsewhere. The signatures assume word-oriented set storage with sizes expressed in bits.

## Integration Points
These declarations provide the C-side contract that the Modula-2 `SYSTEM` module and generated code use when set operations cannot be fully inlined by the compiler.

## Risks
The header fixes `SYSTEM_BYTESPERWORD` at `4`, which is a notable portability assumption if host word-size expectations diverge. Because the API operates on raw buffers and explicit high bounds, off-by-one mistakes or mismatched size conventions would be hard to diagnose.

## Test/Build Signals
Build signal is successful compilation of callers and providers against the same header. Runtime validation should exercise left/right shifts and rotations across set sizes larger than one word, including signed-count entry points.
