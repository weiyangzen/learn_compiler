# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/sub_f16_notrap.c

## Purpose
- This file is a GCC AArch64 SVE ACLE assembly test for half-precision subtraction intrinsics. It checks that the `svsub_*` family for `svfloat16_t` lowers to the expected `fsub`, `fsubr`, `fadd`, `movprfx`, and immediate forms under the different ACLE predication policies.
- Unlike the store tests, this file is about operand selection and predication semantics rather than address formation. It exercises merge (`_m`), zeroing (`_z`), and don’t-care/agnostic (`_x`) forms, plus scalar-immediate and scalar-register variants, to verify that GCC picks the right fused SVE arithmetic form for each contract.
- The `_notrap` variant adds `-fno-trapping-math`, narrowing the test to the non-trapping math model and documenting that these codegen choices must remain stable even when trapping constraints are relaxed.

## Important APIs/Data Structures
- The core APIs are the typed intrinsics `svsub_f16_m`, `svsub_f16_z`, `svsub_f16_x`, their scalar-immediate/register companions such as `svsub_n_f16_m`, and the overloaded spellings `svsub_m`, `svsub_z`, and `svsub_x` used as side-by-side equivalents inside the same wrapper macros.
- The helper macros `TEST_UNIFORM_Z` and `TEST_UNIFORM_ZD` build small functions over `svfloat16_t`, `svbool_t`, and `__fp16` inputs. The `_ZD` variant is specifically used for scalar half-precision operands sourced from `h4`/`d4` in the expected assembly comments.
- Important data shapes are not structs but operand classes: tied destination/source registers, untied vector registers, scalar immediates encodable as FP immediates, non-encodable immediates that require `fmov`, and full-true predicates created by `svptrue_b16()` in the final `_x` coverage cluster.

## Control Flow
- The file is organized as a sequence of wrapper families: first `_m`, then `_z`, then `_x`, and finally `_x` with `svptrue_b16()` to test the fully-active predicate special case. Within each family, the file iterates tied-source, untied-source, scalar-register, and scalar-immediate variants.
- Each wrapper is paired with a regex comment that describes the exact function body expected after lowering. The wrappers themselves contain only one expression assignment, so all meaningful control flow is in compile-time selection: overload resolution, predication-mode lowering, tied-register handling, and immediate canonicalization.
- Negative immediates are important here: several cases intentionally expect `fadd` instead of `fsub` because subtracting a negative constant should be canonicalized into addition. Larger constants such as `2` or `-2` also probe whether GCC uses inline FP immediates or materializes a constant with `fmov`.
- The final `ptrue_...` cases check that `_x` with an all-true predicate can shed unnecessary `movprfx` setup and collapse toward straight arithmetic when the mask no longer suppresses any lanes.
- In the `_notrap` file, the same wrapper progression is repeated under `-fno-trapping-math`, so differences in `movprfx` placement or operand ordering become visible as assembly regressions rather than semantic runtime failures.

## Dependencies
- The direct dependency is `test_sve_acle.h`, which provides the SVE ACLE declarations, wrapper macros, and `CHECK_ASM` conditional path needed by `check-function-bodies`.
- The file depends on the AArch64 SVE assembler printer understanding regex-visible idioms such as `movprfx`, `fsubr`, and lane-specific suffixes like `.h`. It also depends on the front end preserving overloaded and typed intrinsic equivalence through expansion.
- DejaGNU directives drive the build: both files use `dg-final` with `check-function-bodies`, and the `_notrap` variant adds a build-time compiler-option dependency via `dg-additional-options`.

## Integration Points
- This source sits in the same ACLE asm test suite as the store files but targets arithmetic lowering instead of memory ops, giving the AArch64 backend a focused regression signal for half-precision predicated subtraction.
- It integrates multiple compiler subsystems at once: ACLE overload resolution, vector predicate semantics, floating-point immediate recognition, tied-register copy insertion, and backend selection between `fsub` and `fsubr` based on operand order.
- Because typed and overloaded calls are paired in every wrapper, the file also validates that the generic ACLE overload layer does not drift from the explicitly typed half-precision intrinsics.

## Risks
- These tests are intentionally sensitive to instruction spelling and copy insertion. A backend change that remains semantically correct but alters `movprfx` placement, register tie-breaking, or `fsub` versus `fsubr` selection can trip the regexes.
- The coverage is broad for code generation shape but narrow for semantics: it does not execute any arithmetic, so it cannot detect wrong numerical results unless they also manifest as a different instruction sequence.
- Immediate-handling cases are especially brittle because acceptance depends on exact FP-immediate encodings and canonicalization decisions. Changes to constant folding or trapping-math legality can therefore produce failures that need manual interpretation.
- The `_notrap` variant has an additional maintenance risk: if GCC intentionally diverges between trapping and non-trapping math models, this file must be kept aligned with that policy rather than assumed identical forever.

## Test/Build Signals
- The build/test oracle is purely assembly based. `check-function-bodies` validates `56` tiny wrappers, which gives this file unusually dense local coverage for one intrinsic family.
- Coverage spans three predication contracts (`_m`, `_z`, `_x`), vector-vector and vector-scalar forms, tied and untied register configurations, positive and negative immediates, and the `svptrue_b16()` fast path for `_x`.
- Relevant directives present in the source: `{ dg-additional-options "-fno-trapping-math" }`; `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
