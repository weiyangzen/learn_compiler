# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/builtins-3-p8.c

## Purpose
This compile-only Power8 test checks packing, popcount, multiply-even/odd, multiply-round-add, and negate builtin mappings.

## Important APIs/Data Structures
- Defined entry points: `test_eq_long_long`, `test_vsi_packs_vusi_vusi`, `test_vsi_packs_vssi_vssi`, `test_vsi_packs_vsi_vsi`, `test_vsi_packs_vui_vui`, `test_vsi_packs_vsll_vsll`, `test_vui_packs_vull_vull`, `test_vsi_packsu_vssi_vssi`, `test_vsi_packsu_vusi_vusi`, `test_vsi_packsu_vsll_vsll`, `test_vsi_packsu_vull_vull`, `test_vsi_packsu_vsi_vsi`, and 19 more.
- Key builtins/intrinsics: `vec_cmpeq`, `vec_packs`, `vec_packsu`, `vec_popcnt`, `vec_mradds`, `vec_mule`, `vec_mulo`, `vec_neg`.
- Data layout notes: Altivec/VSX vector lane types are central to the test.

## Control Flow
The control flow is intentionally shallow: wrapper functions load or forward arguments, invoke one builtin form, and return. DejaGNU inspects the emitted assembly rather than executing the code.

## Dependencies
Headers: `altivec.h`. Target gating is expressed through `/* { dg-require-effective-target powerpc_vsx } */`. Compilation settings come from `/* { dg-options "-maltivec -mdejagnu-cpu=power8 -mvsx" } */`.

## Integration Points
Backend integration is asserted through explicit assembler scans such as `"vcmpequd" 1`, `"vpksdss"  1`, `"vpkudus"  2`, `"vpkuhus"  2`, `"vpkshss"  1`, `"vpkshus"  1`.

## Risks
Assembler scans are sensitive to backend refactors; equivalent instruction sequences can still break the expected pattern.

## Test/Build Signals
- Primary mode: compile-only.
- Harness directives: `/* { dg-do compile } */`
- Options: `/* { dg-options "-maltivec -mdejagnu-cpu=power8 -mvsx" } */`
- Target gates: `/* { dg-require-effective-target powerpc_vsx } */`
- Assembler expectations: `"vcmpequd" 1`, `"vpksdss"  1`, `"vpkudus"  2`, `"vpkuhus"  2`, `"vpkshss"  1`, `"vpkshus"  1`, `"vpksdus"  1`, `"vpkuwus"  2`
