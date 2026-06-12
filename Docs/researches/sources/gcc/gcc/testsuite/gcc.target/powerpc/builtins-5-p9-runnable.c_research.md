# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-5-p9-runnable.c

## Purpose
This runnable Power9 test validates length-limited vector load/store helpers such as `vec_xl_len` and `vec_xst_len` with byte-level expected outputs.

## Important APIs/Data Structures
- Defined entry points: `result_wrong`, `main`.
- Key builtins/intrinsics: `vec_xl_len`, `vec_xl_len_r`, `vec_xst_len`, `vec_xst_len_r`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 24 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `stdint.h`, `stdio.h`, `inttypes.h`, `altivec.h`, `stdio.h`. Target gating is expressed through `/* { dg-require-effective-target p9vector_hw } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power9 -O2" } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run { target lp64 } } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power9 -O2" } */`
- Target gates: `/* { dg-require-effective-target p9vector_hw } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
