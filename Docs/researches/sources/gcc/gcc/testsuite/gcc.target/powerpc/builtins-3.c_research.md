# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-3.c

## Purpose
This compile-only test verifies classic Altivec builtin mappings such as comparisons, shifts, nabs, and compare-by-byte operations.

## Important APIs/Data Structures
- Defined entry points: `test_eq_char`, `test_eq_short`, `test_eq_int`, `test_nabs_char`, `test_nabs_short`, `test_nabs_int`, `test_sll_vsc_vsc_vsuc`, `test_sll_vuc_vuc_vuc`, `test_sll_vsi_vsi_vuc`, `test_sll_vui_vui_vuc`, `test_sll_vp_vp_vuc`, `test_sll_vssi_vssi_vuc`, and 18 more.
- Key builtins/intrinsics: `vec_cmpeq`, `vec_nabs`, `vec_sll`, `vec_slo`, `vec_cmpb`.
- Data layout notes: Altivec/VSX vector lane types are central to the test.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Headers: `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target powerpc_altivec } */`. Compilation settings come from `/* { dg-options "-maltivec" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"vcmpequb" 1`, `"vcmpequh" 1`, `"vcmpequw" 1`, `"vsububm"  1`, `"vsubuhm"  1`, `"vsubuwm"  1`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile } */`
- Options: `/* { dg-options "-maltivec" } */`
- Target gates: `/* { dg-require-effective-target powerpc_altivec } */`
- Assembler expectations: `"vcmpequb" 1`, `"vcmpequh" 1`, `"vcmpequw" 1`, `"vsububm"  1`, `"vsubuhm"  1`, `"vsubuwm"  1`, `"vminsb"   1`, `"vminsh"   1`
