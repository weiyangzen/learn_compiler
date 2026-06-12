# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/bfp/scalar-insert-exp-16.c

## Purpose
This runnable test validates the semantics of `scalar_insert_exp` by rebuilding floating-point values from known significand and exponent encodings and comparing them against expected IEEE results.

## Important APIs/Data Structures
- Defined entry points: `insert_exponent`, `insert_exponent2`, `main`.
- Key builtins/intrinsics: `scalar_insert_exp`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. 128-bit scalar or vector forms are part of the coverage surface. A union is used for bit reinterpretation or lane inspection. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch.

## Dependencies
Headers: `altivec.h`, `stdlib.h`, `stdio.h`. Target gating is expressed through `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target p9vector_hw } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power9 -save-temps" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `{\mxsiexpqp\M} 2`. Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern. The file depends on 128-bit type support, ABI details, and exact bit-level layout assumptions. The floating-point tests assume exact IEEE encodings and may also be sensitive to endian-specific representation details.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run { target { powerpc*-*-* } } } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power9 -save-temps" } */`
- Target gates: `/* { dg-require-effective-target lp64 } */`; `/* { dg-require-effective-target p9vector_hw } */`
- Assembler expectations: `{\mxsiexpqp\M} 2`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
