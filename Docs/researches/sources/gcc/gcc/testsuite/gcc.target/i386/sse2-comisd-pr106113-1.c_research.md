# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-comisd-pr106113-1.c

## Purpose
This file exercises ordered scalar double-precision compare intrinsic behavior. It is part of the PR106113 regression coverage for NaN-sensitive compare lowering. The expected outcome is specific generated code or vectorizer diagnostics rather than runtime execution.

## Important APIs/Data Structures
- Headers: `xmmintrin.h`.
- Local entry points/helpers: `sse2_comisd_test`.
- Notable scalar/vector types: `__m128d`.

## Control Flow
- This is a compile-focused testcase, so success is determined by frontend acceptance plus any assembler/vectorizer checks attached through DejaGnu directives.

## Dependencies
- Primary compiler options: `-msse2 -O2`.

## Integration Points
- The testcase exercises GCC through canonical x86 intrinsic headers, indirectly covering the builtin mappings and target-specific inline definitions those headers expose.

## Risks
- NaN and unordered comparison semantics are fragile; backend changes can keep compiling while silently changing the boolean result or branch strategy this regression is meant to pin down.
- Assembler and dump-pattern matching is brittle across target triples, assembler syntaxes, and backend peephole changes even when semantic correctness is unchanged.

## Test/Build Signals
- Mode: `compile`.
- Key compile flags: `-msse2 -O2`.
- Backend checks: `comisd\[ \\t\]+\[^\n\]*\[^\n\]*%xmm\[0-9\]+(?:\n|\[ \\t\]+#)`; `jp`.
