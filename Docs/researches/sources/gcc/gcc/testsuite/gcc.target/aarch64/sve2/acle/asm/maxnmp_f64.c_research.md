# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/maxnmp_f64.c

## Purpose
This file checks pairwise max/min lowering for `maxnmp_f64` across merge and `_x` forms. The emphasis is on whether GCC preserves operand ties and emits the expected `f*` or integer pairwise instruction with minimal prefixing.

## Important APIs/Data Structures
- Harness macros used: `TEST_UNIFORM_Z`.
- ACLE entry points visible in this file include `svfloat64_t`, `svmaxnmp_f64_m`, `svmaxnmp_m`, `svmaxnmp_f64_x`, `svmaxnmp_x`, `svptrue_b64`.
- Data types exercised: `svfloat64_t`.
- Predicate helpers referenced directly: `svptrue_b64`.

## Control Flow
- The file is declarative: each block comment defines the expected assembly regex for one generated function, and the following harness macro instantiates a typed and overloaded intrinsic call pair to compare against that expectation.
- The file walks through tied-first-operand, tied-second-operand, untied, and `svptrue_*` cases so both operand shuffling and full-predicate expansion are covered.
- Named cases in source order: `maxnmp_f64_m_tied1`, `maxnmp_f64_m_tied2`, `maxnmp_f64_m_untied`, `maxnmp_f64_x_tied1`, `maxnmp_f64_x_tied2`, `maxnmp_f64_x_untied`, `ptrue_maxnmp_f64_x_tied1`, `ptrue_maxnmp_f64_x_tied2`, `ptrue_maxnmp_f64_x_untied`.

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
- Assembly matching is centered on these mnemonics: `fmaxnmp` x6, `movprfx` x4, `ptrue` x3, `mov` x2.
- Test-case count: 9 macro-expanded functions.
