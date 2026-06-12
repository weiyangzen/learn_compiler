# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/maxnm_bf16.c

## Purpose
This file exercises BF16 comparison-style intrinsics in `maxnm_bf16`. It verifies both vector-vector and vector-scalar forms, including immediate materialization and predicate-policy differences.

## Important APIs/Data Structures
- Harness macros used: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZD`.
- ACLE entry points visible in this file include `svbfloat16_t`, `svmaxnm_bf16_m`, `svmaxnm_m`, `svmaxnm_n_bf16_m`, `svmaxnm_bf16_z`, `svmaxnm_z`, `svmaxnm_n_bf16_z`, `svmaxnm_bf16_x`, `svmaxnm_x`, `svmaxnm_n_bf16_x`, `svptrue_b16`.
- Data types exercised: `svbfloat16_t`, `__bf16`.
- Predicate helpers referenced directly: `svptrue_b16`.

## Control Flow
- The file is declarative: each block comment defines the expected assembly regex for one generated function, and the following harness macro instantiates a typed and overloaded intrinsic call pair to compare against that expectation.
- Coverage spans merge, zeroing, and `_x` forms, then scalar-from-register and scalar-immediate cases. Several untied cases intentionally allow more than one valid `movprfx` placement via regex alternation.
- Named cases in source order: `maxnm_bf16_m_tied1`, `maxnm_bf16_m_tied2`, `maxnm_bf16_m_untied`, `maxnm_h4_bf16_m_tied1`, `maxnm_h4_bf16_m_untied`, `maxnm_1_bf16_m`, `maxnm_0p5_bf16_m`, `maxnm_m1_bf16_m`, `maxnm_m0p5_bf16_m`, `maxnm_m2_bf16_m_tied1`, and 17 more.

## Dependencies
- `test_sve_acle.h` supplies the harness macros used to materialize each test function.
- DejaGnu directives in the file control feature gating, skip behavior, and assembly-body verification.
- Local `#pragma GCC target` settings enable the architectural extension required by the intrinsic family.
- `STREAMING_COMPATIBLE` conditionals alter coverage in streaming mode, either by skipping the file or by adding `+sme2` when streaming-compatible encodings are intended to work.

## Integration Points
- The file integrates with GCC's AArch64 ACLE lowering path by comparing typed intrinsics with overloaded aliases inside the same harness macro.
- It checks that predicate policy and destination tie-offs map to the exact mnemonic without extra data-movement noise.
- Several cases rely on `svptrue_*` to prove that full-predicate expansion still yields the intended instruction sequence.

## Risks
- BF16 constant materialization is a key risk here because immediates such as `0.5` are verified through expected `fmov` encodings rather than through numerical execution.
- The alternation-based regexes for some untied `_z` and `_x` cases accept more than one valid sequence, which protects against overfitting but can hide subtle quality regressions.

## Test/Build Signals
- DejaGnu directives present: `{ dg-do assemble { target aarch64_asm_sve-b16b16_ok } }`; `{ dg-do compile { target { ! aarch64_asm_sve-b16b16_ok } } }`; `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- Target pragmas present: `+sve-b16b16`; `+sme2`.
- Assembly matching is centered on these mnemonics: `bfmaxnm` x27, `movprfx` x14, `fmov` x9, `mov` x7.
- Test-case count: 27 macro-expanded functions.
