# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-cmp-error.c

## Purpose
This file exercises compare intrinsic lowering and predicate handling. The expected outcome is a front-end or target-specific compilation diagnostic.

## Important APIs/Data Structures
- Headers: `x86intrin.h`.
- Local entry points/helpers: `test`.
- Notable scalar/vector types: `__m128`, `__m128d`.

## Control Flow
- There is no runtime execution path; compilation itself is the test, and the annotated source lines are expected to trigger the specified diagnostics.

## Dependencies
- Primary compiler options: `-O0 -msse2 -mno-avx`.

## Integration Points
- The testcase exercises GCC through canonical x86 intrinsic headers, indirectly covering the builtin mappings and target-specific inline definitions those headers expose.

## Risks
- The file is coupled to exact diagnostic wording and option gating, so harmless wording churn or builtin-renaming can cause false negatives.

## Test/Build Signals
- Mode: `compile`.
- Key compile flags: `-O0 -msse2 -mno-avx`.
- Expected diagnostics: `'__builtin_ia32_cmpsd' needs isa option -mavx`; `'__builtin_ia32_cmpss' needs isa option -mavx`; `'__builtin_ia32_cmppd' needs isa option -mavx`; `'__builtin_ia32_cmpps' needs isa option -mavx`.
