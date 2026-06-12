# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/mla_bf16.c

## Purpose
This file validates BF16 multiply-accumulate lowering for `mla_bf16`. It covers vector-vector, scalar-from-register, scalar-immediate, and predicate-policy variants while checking the exact `bfmla` sequences GCC emits.

## Important APIs/Data Structures
- Harness macros used: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`.
- ACLE entry points visible in this file include `svbfloat16_t`, `svmla_bf16_m`, `svmla_m`, `svmla_n_bf16_m`, `svmla_bf16_z`, `svmla_z`, `svmla_n_bf16_z`, `svmla_bf16_x`, `svmla_x`, `svmla_n_bf16_x`, `svptrue_b16`.
- Data types exercised: `svbfloat16_t`, `__bf16`.
- Predicate helpers referenced directly: `svptrue_b16`.

## Control Flow
- The file is declarative: each block comment defines the expected assembly regex for one generated function, and the following harness macro instantiates a typed and overloaded intrinsic call pair to compare against that expectation.
- The sequence progresses from simple tied cases to untied forms, then to scalar or lane specializations and reserved-register stress cases that force register moves or save/restore patterns.
- Lane or immediate coverage includes `2`.
- Named cases in source order: `mla_bf16_m_tied1`, `mla_bf16_m_tied2`, `mla_bf16_m_tied3`, `mla_bf16_m_untied`, `mla_h4_bf16_m_tied1`, `mla_h4_bf16_m_untied`, `mla_2_bf16_m_tied1`, `mla_2_bf16_m_untied`, `mla_bf16_z_tied1`, `mla_bf16_z_tied2`, and 21 more.

## Dependencies
- `test_sve_acle.h` supplies the harness macros used to materialize each test function.
- DejaGnu directives in the file control feature gating, skip behavior, and assembly-body verification.
- Local `#pragma GCC target` settings enable the architectural extension required by the intrinsic family.
- `STREAMING_COMPATIBLE` conditionals alter coverage in streaming mode, either by skipping the file or by adding `+sme2` when streaming-compatible encodings are intended to work.

## Integration Points
- The file integrates with GCC's AArch64 ACLE lowering path by comparing typed intrinsics with overloaded aliases inside the same harness macro.
- It exercises register tying, `movprfx` insertion, scalar/lane materialization, and special register handling in the arithmetic combiner.
- Several cases rely on `svptrue_*` to prove that full-predicate expansion still yields the intended instruction sequence.

## Risks
- Register overlap and lane/scalar extraction are the main hazards. These files explicitly exercise tied operands, high-numbered lane registers, and constant/scalar forms to catch rewriting bugs.

## Test/Build Signals
- DejaGnu directives present: `{ dg-do assemble { target aarch64_asm_sve-b16b16_ok } }`; `{ dg-do compile { target { ! aarch64_asm_sve-b16b16_ok } } }`; `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- Target pragmas present: `+sve-b16b16`; `+sme2`.
- Assembly matching is centered on these mnemonics: `bfmla` x24, `movprfx` x18, `mov` x16, `ptrue` x7.
- Test-case count: 31 macro-expanded functions.
