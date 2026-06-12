# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-3-p9-runnable.c

## Purpose
This runnable variant validates vector builtin semantics with explicit expected lane values for the operations covered in the file.

## Important APIs/Data Structures
- Defined entry points: `main`, `vec_extract_fp_from_shorth`.
- Key builtins/intrinsics: `vec_extract_fp32_from_shorth`, `vec_extract_fp32_from_shortl`, `vec_extract_fp_from_shorth`, `vec_extract_fp_from_shortl`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 8 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `stdio.h`, `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target p9vector_hw } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power9 -O2" } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power9 -O2" } */`
- Target gates: `/* { dg-require-effective-target p9vector_hw } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
