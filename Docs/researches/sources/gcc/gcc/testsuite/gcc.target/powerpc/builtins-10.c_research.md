# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-10.c

## Purpose
This compile-only stress test covers a broad Power8 Altivec/VSX builtin overload matrix and uses scan directives to lock down expected lowering patterns.

## Important APIs/Data Structures
- Defined entry points: `test_vec_sel_ssb`, `test_vec_sel_ssu`, `test_vec_sel_uub`, `test_vec_sel_uuu`, `test_vec_sel_bbb`, `test_vec_sel_bbu`.
- Key builtins/intrinsics: `vec_sel`.
- Data layout notes: Altivec/VSX vector lane types are central to the test. 128-bit scalar or vector forms are part of the coverage surface.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Headers: `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target powerpc_altivec } */`. Compilation settings come from `/* { dg-options "-O2 -maltivec" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"xxsel" 6`, `"xxsel" 6`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern. The file depends on 128-bit type support, ABI details, and exact bit-level layout assumptions.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile { target int128 } } */`
- Options: `/* { dg-options "-O2 -maltivec" } */`
- Target gates: `/* { dg-require-effective-target powerpc_altivec } */`
- Assembler expectations: `"xxsel" 6`, `"xxsel" 6`
