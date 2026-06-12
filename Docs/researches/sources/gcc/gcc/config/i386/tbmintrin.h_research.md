# Research: sources/gcc/gcc/config/i386/tbmintrin.h

## Purpose
This header exposes AMD TBM (Trailing Bit Manipulation) intrinsics for GCC's x86 general-purpose intrinsic family. It wraps a mix of true backend builtins and pure C bit-twiddling identities behind the expected intrinsic names.

## Important APIs/Data Structures
The public APIs include `__bextri_u32`, `__blcfill_u32`, `__blci_u32`, `__blcic_u32`, `__blcmsk_u32`, `__blcs_u32`, `__blsfill_u32`, `__blsic_u32`, `__t1mskc_u32`, and `__tzmsk_u32`, plus matching 64-bit forms under `__x86_64__`. `__bextri_*` maps to backend builtins, while most of the others are implemented as direct arithmetic/bitwise expressions in C.

## Control Flow
The file first enforces inclusion through `x86gprintrin.h`, then conditionally enables `target("tbm")`. Under `__OPTIMIZE__`, `__bextri_u32` and `__bextri_u64` are inline functions; without optimization they become macro wrappers. The remaining intrinsics are always inline arithmetic wrappers with no branching.

## Dependencies
The header depends on the `tbm` target feature, GCC builtins for `bextri`, and `x86gprintrin.h`. It also relies on `__x86_64__` to decide whether to expose the 64-bit forms.

## Integration Points
`sources/gcc/gcc/config/i386/x86gprintrin.h` includes this file, making TBM part of the x86 GPR intrinsic umbrella. The backend only needs explicit builtin lowering for the extract-range operations; the arithmetic forms integrate as normal inline C expressions.

## Risks
The mixed implementation strategy is the main maintenance risk. Because most APIs are open-coded rather than forced through dedicated builtins, semantic fidelity depends on those expressions matching the architectural TBM definitions exactly. The feature gating can also be misleading for users, since some operations are compile-time C expressions and do not strictly require TBM instructions even though the header advertises them under the TBM feature.

## Test/Build Signals
The direct include guard, `tbm` target push/pop, and optimized/non-optimized split for `__bextri_*` are the main signals. Useful tests should verify both semantic results and, where intended, instruction selection for the builtin-backed forms.
