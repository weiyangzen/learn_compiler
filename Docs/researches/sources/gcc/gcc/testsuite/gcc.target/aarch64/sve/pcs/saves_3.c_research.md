# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/pcs/saves_3.c

## Purpose
This compile-only test verifies that standard PCS callers, explicit `aarch64_vector_pcs` callers, and callers whose own signatures mention SVE types all emit the same simple call sequence when forwarding an SVE argument. The intent is to catch unnecessary save/restore differences introduced purely by function attribution or typing.

## Important APIs/Data Structures
The visible APIs are `standard_caller`, `vpcs_caller`, `sve_caller`, and their function-pointer variants. Important SVE operations are `svdup_s8`, `svdup_s16`, and the implicit ABI treatment of `svbool_t` and `__SVInt16_t` arguments.

## Control Flow
Each function is linear: materialize a constant vector in `z0`, call either `sve_callee` or an indirect callee, add one to the returned integer, and return. The assembly comments are the oracle; `check-function-bodies` matches the expected prologue and `bl` or `blr` sequence.

## Dependencies
Dependencies are `arm_sve.h`, the external declaration `int sve_callee(svint8_t)`, the `aarch64_vector_pcs` attribute, and DejaGNU assembly-body matching. Includes: arm_sve.h. Directives: { dg-do compile }; { dg-options "-O -g" }; { dg-final { check-function-bodies "**" "" "" { target lp64 } } }

## Integration Points
The file sits on the boundary between the front end that assigns PCS metadata and the AArch64 back end that lowers SVE arguments into concrete call sequences. It is a regression test for mixed standard/SVE caller shapes rather than for arithmetic behavior.

## Risks
The regex oracle is intentionally strict, so harmless changes in frame setup or register allocation can fail the test even if the generated code remains semantically correct. That brittleness is the price for catching ABI-shape regressions early.

## Test/Build Signals
Build signals are `dg-do compile`, `-O -g`, LP64 gating, and six embedded `check-function-bodies` regexes. File directives: { dg-do compile }; { dg-options "-O -g" }; { dg-final { check-function-bodies "**" "" "" { target lp64 } } }

