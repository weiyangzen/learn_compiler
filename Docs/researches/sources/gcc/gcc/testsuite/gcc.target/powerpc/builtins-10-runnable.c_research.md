# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-10-runnable.c

## Purpose
This compile-only stress test covers a broad Power8 Altivec/VSX builtin overload matrix and uses scan directives to lock down expected lowering patterns.

## Important APIs/Data Structures
- Defined entry points: `main`, `print_i128`, `check_u128_result`, `check_s128_result`, `check_b128_result`.
- Key builtins/intrinsics: `vec_sel`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. 128-bit scalar or vector forms are part of the coverage surface. A union is used for bit reinterpretation or lane inspection. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 1 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `altivec.h`, `stdio.h`. Target gating is expressed through `/* { dg-require-effective-target vmx_hw } */`. Compilation settings come from `/* { dg-options "-maltivec -O2 " } */`.

## Integration Points
Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
The file depends on 128-bit type support, ABI details, and exact bit-level layout assumptions.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run { target int128 } } */`
- Options: `/* { dg-options "-maltivec -O2 " } */`
- Target gates: `/* { dg-require-effective-target vmx_hw } */`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
