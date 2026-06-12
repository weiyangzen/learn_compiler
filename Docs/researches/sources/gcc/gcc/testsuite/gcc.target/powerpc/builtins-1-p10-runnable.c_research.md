# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-1-p10-runnable.c

## Purpose
This runnable Power10 test validates newer integer vector arithmetic builtins such as divide, extended divide, modulo, multiply-high, and vector multiply.

## Important APIs/Data Structures
- Defined entry points: `main`.
- Key builtins/intrinsics: `vec_div`, `vec_dive`, `vec_mod`, `vec_mulh`, `vec_mul`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch. The file contains 18 explicit loop(s) to sweep multiple cases.

## Dependencies
Headers: `stdint.h`, `stdio.h`, `math.h`, `altivec.h`, `stdio.h`. Target gating is expressed through `/* { dg-require-effective-target power10_hw } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power10 -save-temps" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `{\mvdivsw\M} 1`, `{\mvdivuw\M} 1`, `{\mvdivsd\M} 1`, `{\mvdivud\M} 1`, `{\mvdivesw\M} 1`, `{\mvdiveuw\M} 1`. Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power10 -save-temps" } */`
- Target gates: `/* { dg-require-effective-target power10_hw } */`
- Assembler expectations: `{\mvdivsw\M} 1`, `{\mvdivuw\M} 1`, `{\mvdivsd\M} 1`, `{\mvdivud\M} 1`, `{\mvdivesw\M} 1`, `{\mvdiveuw\M} 1`, `{\mvdivesd\M} 1`, `{\mvdiveud\M} 1`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
