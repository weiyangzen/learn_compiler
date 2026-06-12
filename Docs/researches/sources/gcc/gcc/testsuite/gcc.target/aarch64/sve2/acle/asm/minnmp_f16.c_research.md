# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/minnmp_f16.c

## Purpose
This file checks pairwise max/min lowering for `minnmp_f16` across merge and `_x` forms. The emphasis is on whether GCC preserves operand ties and emits the expected `f*` or integer pairwise instruction with minimal prefixing.

## Important APIs/Data Structures
- Harness macros used: `TEST_UNIFORM_Z`.
- ACLE entry points visible in this file include `svfloat16_t`, `svminnmp_f16_m`, `svminnmp_m`, `svminnmp_f16_x`, `svminnmp_x`, `svptrue_b16`.
- Data types exercised: `svfloat16_t`.
- Predicate helpers referenced directly: `svptrue_b16`.

## Control Flow
- The file is declarative: each block comment defines the expected assembly regex for one generated function, and the following harness macro instantiates a typed and overloaded intrinsic call pair to compare against that expectation.
- The file walks through tied-first-operand, tied-second-operand, untied, and `svptrue_*` cases so both operand shuffling and full-predicate expansion are covered.
- Named cases in source order: `minnmp_f16_m_tied1`, `minnmp_f16_m_tied2`, `minnmp_f16_m_untied`, `minnmp_f16_x_tied1`, `minnmp_f16_x_tied2`, `minnmp_f16_x_untied`, `ptrue_minnmp_f16_x_tied1`, `ptrue_minnmp_f16_x_tied2`, `ptrue_minnmp_f16_x_untied`.

## Dependencies
- `test_sve_acle.h` supplies the harness macros used to materialize each test function.
- DejaGnu directives in the file control feature gating, skip behavior, and assembly-body verification.

## Integration Points
- The file integrates with GCC's AArch64 ACLE lowering path by comparing typed intrinsics with overloaded aliases inside the same harness macro.
- It checks that predicate policy and destination tie-offs map to the exact mnemonic without extra data-movement noise.
- Several cases rely on `svptrue_*` to prove that full-predicate expansion still yields the intended instruction sequence.

## Risks
- Pairwise max/min codegen is sensitive to operand tying. The explicit `movprfx` expectations make backend changes visible, but they can also require regex maintenance when legal instruction selection evolves.

## Test/Build Signals
- DejaGnu directives present: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- Assembly matching is centered on these mnemonics: `fminnmp` x6, `movprfx` x4, `ptrue` x3, `mov` x2.
- Test-case count: 9 macro-expanded functions.
