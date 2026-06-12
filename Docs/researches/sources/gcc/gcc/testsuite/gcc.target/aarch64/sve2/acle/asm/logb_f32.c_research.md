# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/logb_f32.c

## Purpose
This file checks `svlogb` lowering for the `logb_f32` variant. It focuses on how merge (`_m`), zeroing (`_z`), and don't-care (`_x`) forms map to `flogb` plus any required `movprfx` setup.

## Important APIs/Data Structures
- Harness macros used: `TEST_DUAL_Z`.
- ACLE entry points visible in this file include `svint32_t`, `svfloat32_t`, `svlogb_f32_m`, `svlogb_m`, `svlogb_f32_z`, `svlogb_z`, `svlogb_f32_x`, `svlogb_x`, `svptrue_b32`.
- Data types exercised: `svint32_t`, `svfloat32_t`.
- Predicate helpers referenced directly: `svptrue_b32`.

## Control Flow
- The file is declarative: each block comment defines the expected assembly regex for one generated function, and the following harness macro instantiates a typed and overloaded intrinsic call pair to compare against that expectation.
- The sequence moves through `_m`, `_z`, and `_x` policy variants and ends with a `svptrue_*` case that checks full-predicate expansion.
- Named cases in source order: `logb_f32_m_tied1`, `logb_f32_m_untied`, `logb_f32_z`, `logb_f32_x`, `ptrue_logb_f32_x`.

## Dependencies
- `test_sve_acle.h` supplies the harness macros used to materialize each test function.
- DejaGnu directives in the file control feature gating, skip behavior, and assembly-body verification.

## Integration Points
- The file integrates with GCC's AArch64 ACLE lowering path by comparing typed intrinsics with overloaded aliases inside the same harness macro.
- It checks that predicate policy and destination tie-offs map to the exact mnemonic without extra data-movement noise.
- Several cases rely on `svptrue_*` to prove that full-predicate expansion still yields the intended instruction sequence.

## Risks
- Predicate policy regressions are the main concern: `_m`, `_z`, and `_x` variants differ only in merge/zero semantics, so incorrect `movprfx` insertion can silently break codegen.

## Test/Build Signals
- DejaGnu directives present: `{ dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }`.
- Assembly matching is centered on these mnemonics: `flogb` x4, `movprfx` x3, `ptrue` x1.
- Test-case count: 5 macro-expanded functions.
