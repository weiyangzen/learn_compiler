# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-4.c

## Purpose
This compile-only test verifies VSX builtin lowering for slide, shift, nabs, and vector rotate/shift operations across several element types.

## Important APIs/Data Structures
- Defined entry points: `test_shift_left_double`, `test_nabs_float`, `test_nabs_double`, `test_sll_vbll_vbll_vuc`, `test_sll_vbll_vbll_vull`, `test_sll_vbll_vbll_vus`, `test_slo_vsll_slo_vsll_vsc`, `test_slo_vsll_slo_vsll_vuc`, `test_slo_vull_slo_vull_vsc`, `test_slo_vull_slo_vull_vuc`, `test_vsc_sldw_vsc_vsc`, `test_vuc_sldw_vuc_vuc`, and 10 more.
- Key builtins/intrinsics: `vec_sld`, `vec_nabs`, `vec_sll`, `vec_slo`, `vec_sldw`.
- Data layout notes: Altivec/VSX vector lane types are central to the test.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Headers: `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target powerpc_vsx } */`. Compilation settings come from `/* { dg-options "-mvsx" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"vsldoi"    1`, `"xvnabssp"  1`, `"xvnabsdp"  1`, `"vslo"      4`, `"xxlor"     32`, `{\mvsl\M}   5`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile } */`
- Options: `/* { dg-options "-mvsx" } */`
- Target gates: `/* { dg-require-effective-target powerpc_vsx } */`
- Assembler expectations: `"vsldoi"    1`, `"xvnabssp"  1`, `"xvnabsdp"  1`, `"vslo"      4`, `"xxlor"     32`, `{\mvsl\M}   5`, `{\mxxsldwi\M} 10`
