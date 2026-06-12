# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-3-vec_reve-runnable.c

## Purpose
This runnable variant validates vector builtin semantics with explicit expected lane values for the operations covered in the file.

## Important APIs/Data Structures
- Defined entry points: `test_results`, `main`.
- Key builtins/intrinsics: `vec_reve`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. A union is used for bit reinterpretation or lane inspection. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 1 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `altivec.h`, `stdio.h`. Compilation settings come from `/* { dg-options "-O2 -mvsx -mdejagnu-cpu=power7" } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The test is small, but it still encodes target-specific assumptions about code generation or runtime behavior.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run { target { vsx_hw } } } */`
- Options: `/* { dg-options "-O2 -mvsx -mdejagnu-cpu=power7" } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
