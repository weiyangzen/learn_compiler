# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/minnm_bf16_x2.c

## Purpose
This file checks that the SME2 tuple intrinsic `svminnm_bf16_x2` for `svbfloat16x2_t` lowers to the expected `bfminnm` instruction on an `x2` Z-register group, and that the paired single-lane form still uses the same opcode with a scalar Z-lane operand. It is an assembly regression test, not a runtime math test.

## Important APIs/Data Structures
- Tuple data type under test: `svbfloat16x2_t`.
- Scalar lane type used by the single form: `svbfloat16_t`.
- Primary ACLE intrinsic: `svminnm_bf16_x2`.
- Reference intrinsic used in the same wrappers: `svminnm`.
- Test macros referenced from `test_sme2_acle.h`: `TEST_XN`, `TEST_XN_SINGLE`, `TEST_XN_SINGLE_AWKWARD`, and `TEST_XN_SINGLE_Z15`.
- Build/test directives present in this file: explicit `dg-do assemble` / fallback `dg-do compile` gating, `#pragma GCC target "+sve-b16b16"`, `dg-final { check-function-bodies ... }`.

## Control Flow
The source is a sequence of macro-generated wrappers, each preceded by a regex comment describing the required assembly. The `TEST_XN` cases cover straightforward tuple operations plus awkward register placements such as `z18`, `z23`, and `z28` that may force `mov` traffic before or after `bfminnm`. The `TEST_XN_SINGLE` cases then check scalar-lane lowering with destination reuse, source copying, awkward allocator choices, explicit `z15` handling, and remapping of `z16` into an allowed low register. In this file, the macro mix is 8 tuple cases, 7 direct single cases, 1 awkward single case, and 1 `z15`-focused case.

## Dependencies
- `test_sme2_acle.h` for the ACLE declarations and wrapper macros.
- GCC AArch64 SME2/SVE support that recognizes `svminnm_bf16_x2` and emits `bfminnm`.
- BF16-capable assembler support and the file-local pragma.

## Integration Points
The file participates in GCC's `gcc.target/aarch64/sme2/acle-asm` suite, so it validates the path from ACLE intrinsic spelling through builtin expansion and register allocation to the final function-body matcher. The side-by-side use of `svminnm_bf16_x2` and `svminnm` ties the tuple-specific SME2 interface back to the generic operation that should remain semantically aligned.

## Risks
These checks are brittle by design. Benign changes in register allocation, move scheduling, or spill strategy can break the regexes even when semantics are unchanged. The most sensitive spots are the awkward register cases, the explicit `z15` preservation pattern, and the special remap needed when the scalar source arrives in `z16`. The file also does not cover numerical edge cases at execution time.

## Test/Build Signals
A passing build shows `bfminnm` in every wrapper with the expected tuple width and lane form, plus the predicted `mov`, `add`, `sub`, or `str`/`ldr` scaffolding where the regex comments allow it. Regressions appear as wrong opcode families, wrong register-group width, missing low-register remaps, or a mismatch against `check-function-bodies`. For BF16 files, a second signal is whether the `dg-do assemble` / fallback compile gating and pragma keep the file buildable on targets with or without `sve-b16b16` assembler support.
