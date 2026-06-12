# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-load-multi.c

## Purpose
This file exercises load combining and instruction selection. The expected outcome is specific generated code or vectorizer diagnostics rather than runtime execution.

## Important APIs/Data Structures
- Headers: `emmintrin.h`.
- Local entry points/helpers: `load_1`, `load_2`.
- Notable scalar/vector types: `__m128d`.

## Control Flow
- This is a compile-focused testcase, so success is determined by frontend acceptance plus any assembler/vectorizer checks attached through DejaGnu directives.

## Dependencies
- Primary compiler options: `-march=corei7 -O2`.
- Platform-conditional extra options: `-mdynamic-no-pic`.

## Integration Points
- The testcase exercises GCC through canonical x86 intrinsic headers, indirectly covering the builtin mappings and target-specific inline definitions those headers expose.

## Risks
- Assembler and dump-pattern matching is brittle across target triples, assembler syntaxes, and backend peephole changes even when semantic correctness is unchanged.

## Test/Build Signals
- Mode: `compile`.
- Key compile flags: `-march=corei7 -O2`.
- Backend checks: `movup`.
