# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-3-p9.c

## Purpose
This compile-only Power9 test verifies compare-not-equal, nabs/negate, and byte-permute lowering for newer VSX instructions.

## Important APIs/Data Structures
- Defined entry points: `test_ne_char`, `test_ne_short`, `test_ne_int`, `test_ne_long`, `test_nabs_long_long`, `test_neg_long_long`, `test_vull_bperm_vull_vuc`, `test_nabs_char`, `test_nabs_short`, `test_nabs_int`, `test_neg_char`, `test_neg_short`, and 1 more.
- Key builtins/intrinsics: `vec_cmpne`, `vec_nabs`, `vec_neg`, `vec_bperm`.
- Data layout notes: Altivec/VSX vector lane types are central to the test.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Headers: `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target powerpc_vsx } */`. Compilation settings come from `/* { dg-options "-mdejagnu-cpu=power9 -mvsx -O1" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"vcmpneb"  1`, `"vcmpneh"  1`, `"vcmpnew"  1`, `"vcmpequd" 1`, `"xxlnor"   1`, `"xxspltib" 4`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile } */`
- Options: `/* { dg-options "-mdejagnu-cpu=power9 -mvsx -O1" } */`
- Target gates: `/* { dg-require-effective-target powerpc_vsx } */`
- Assembler expectations: `"vcmpneb"  1`, `"vcmpneh"  1`, `"vcmpnew"  1`, `"vcmpequd" 1`, `"xxlnor"   1`, `"xxspltib" 4`, `"vsubudm"  0`, `"vsububm"  2`
