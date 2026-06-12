# Research: sources/gcc/libgcc/config/aarch64/lse.S

## Purpose
This assembly template provides out-of-line AArch64 atomic operations that dispatch at runtime between LSE instructions and traditional LL/SC loops.

## Important APIs/Data Structures
The file is macro-generated around compile-time parameters `SIZE`, `MODEL`, and operation selectors such as `L_cas`, `L_swp`, `L_ldadd`, `L_ldclr`, `L_ldeor`, and `L_ldset`. It uses the hidden gate `__aarch64_have_lse_atomics` and helper macros like `JUMP_IF_NOT_LSE`, `STARTFN`, and `ENDFN`.

## Control Flow
Every generated function starts by loading `__aarch64_have_lse_atomics`; if true it executes either assembler mnemonics or raw `.inst` encodings for the relevant LSE operation, otherwise it falls back to a retry loop built from `LDXR/STXR` or `LDXP/STXP`. Memory-order variants are synthesized by macro selection, with `_sync` forms optionally inserting an explicit `dmb ish`.

## Dependencies
It depends on `aarch64-asm.h`, `auto-target.h`, the LSE runtime gate from `lse-init.c`, and assembler support for either LSE mnemonics or raw encodings.

## Integration Points
These routines back libgcc’s out-of-line atomic builtins on AArch64 and are called directly by generated code when inline atomics are not emitted.

## Risks
The file is macro-dense and build-parameter sensitive, so a wrong `SIZE`/`MODEL` instantiation could silently generate the wrong ABI or memory ordering. Because hidden visibility is part of the design, using these symbols indirectly through PLT would undermine the intended performance model.

## Test/Build Signals
Build signals include successful instantiation for all configured sizes/models and correct assembly with or without `HAVE_AS_LSE`. Runtime signals are identical semantics between LSE and LL/SC paths and branch selection changing when `__aarch64_have_lse_atomics` flips.
