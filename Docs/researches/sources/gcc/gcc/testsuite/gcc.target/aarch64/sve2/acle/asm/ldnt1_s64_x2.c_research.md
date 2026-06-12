# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/ldnt1_s64_x2.c

## Purpose
This file tests signed 64-bit 2-register non-temporal tuple loads. It checks that `svldnt1_s64_x2` and `svldnt1_x2` lower to the doubleword non-temporal mnemonic `ldnt1d`.

## Important APIs/Data Structures
- `TEST_LOAD_COUNT` generates the case functions and assembly checks.
- The main tuple and element types are `svint64x2_t` and `int64_t`.
- The tested APIs are `svldnt1_s64_x2`, `svldnt1_x2`, `svldnt1_vnum_s64_x2`, and `svldnt1_vnum_x2`.
- The addressing logic is expressed with base pointers, `svcntd()` counts, tuple destinations, and `pn` predicates.

## Control Flow
The body is a sequence of generated functions after the target directives and include. It covers base loads, scaled register indexing with `lsl #3`, positive and negative VL displacements, destination tuple variation, predicate remaps, and `vnum` cases including a runtime `x1` multiplier path.

## Dependencies
It depends on `test_sve_acle.h`, the SVE2.1 target pragma configuration, and DejaGnu's function-body checker. No runtime helper or external file is referenced from the source body.

## Integration Points
The file verifies that the signed 64-bit tuple-load ACLE APIs integrate with backend `ldnt1d` selection and with the generic overloaded interface. It also checks tuple destination handling in backend register allocation.

## Risks
Potential failures mostly come from code-shape changes, not from semantic changes. The `addvl` case for `m18`, predicate copying, and the runtime `vnum_x1` case are the most likely pressure points.

## Test/Build Signals
`dg-do assemble` applies when SVE2.1 assembly is supported and compile-only fallback is used otherwise. The final non-ILP32 `check-function-bodies` pass is the relevant success criterion.
