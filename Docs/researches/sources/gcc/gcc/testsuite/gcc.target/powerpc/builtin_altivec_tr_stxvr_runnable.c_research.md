# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtin_altivec_tr_stxvr_runnable.c

## Purpose
This runnable Power10 test validates truncating vector-store builtins for byte, halfword, word, and doubleword destinations and checks the matching `stxvr*` instructions.

## Important APIs/Data Structures
- Defined entry points: `main`.
- Key builtins/intrinsics: `__builtin_altivec_tr_stxvrbx`, `__builtin_altivec_tr_stxvrhx`, `__builtin_altivec_tr_stxvrwx`, `__builtin_altivec_tr_stxvrdx`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. 128-bit scalar or vector forms are part of the coverage surface. A union is used for bit reinterpretation or lane inspection. Fixed arrays hold input fixtures or expected lane patterns.

## Control Flow
Runtime control flow is direct: the test prepares inputs, invokes the wrapper or builtin, compares against an expected result, and aborts on the first mismatch.

## Dependencies
Headers: `altivec.h`, `stdio.h`, `inttypes.h`, `string.h`, `stdlib.h`. Target gating is expressed through `/* { dg-require-effective-target int128 } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power10 -save-temps" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `{\mstxvrbx\M} 1`, `{\mstxvrhx\M} 1`, `{\mstxvrwx\M} 1`, `{\mstxvrdx\M} 1`. Runtime integration with DejaGNU is through process exit status: any `abort` becomes a failing test.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern. The file depends on 128-bit type support, ABI details, and exact bit-level layout assumptions.

## Test/Build Signals
- Primary mode: runtime execution.
- Harness directives: `/* { dg-do run { target power10_hw } } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power10 -save-temps" } */`
- Target gates: `/* { dg-require-effective-target int128 } */`
- Assembler expectations: `{\mstxvrbx\M} 1`, `{\mstxvrhx\M} 1`, `{\mstxvrwx\M} 1`, `{\mstxvrdx\M} 1`
- Runtime oracle: mismatches end in `abort`, so nonzero termination marks failure.
