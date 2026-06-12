# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve2/acle/asm/pmullb_pair_u64.c

## Purpose
This file is a GCC AArch64 SVE/SVE2 ACLE code-generation test for `svpmullb_pair_u64`, `svpmullb_pair`, `svpmullb_pair_n_u64`. It verifies that the wrapper functions generated through `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX` lower to the expected assembly patterns, especially `pmullb`, `mov`.

## Important APIs/Data Structures
- Harness macros used: `TEST_UNIFORM_Z`, `TEST_UNIFORM_ZX`.
- Intrinsics exercised: `svpmullb_pair_u64`, `svpmullb_pair`, `svpmullb_pair_n_u64`.
- Key vector/scalar types: `svuint64_t`, `uint64_t`.
- Expected instruction vocabulary in the comment regexes: `pmullb`, `mov`.

## Control Flow
- There is no algorithmic runtime control flow in the C source; the file is a sequence of macro-generated single-purpose wrappers consumed by the testsuite assembler checker.
- The file defines 7 named cases: `pmullb_pair_u64_tied1`, `pmullb_pair_u64_tied2`, `pmullb_pair_u64_untied`, `pmullb_pair_x0_u64_tied1`, `pmullb_pair_x0_u64_untied`, `pmullb_pair_11_u64_tied1`, `pmullb_pair_11_u64_untied`.
- The cases cover tied operand overlap cases that force or avoid extra moves; untied destination cases that usually require `movprfx` setup; scalar register operand forms; immediate scalar operand forms.
- Target selection is refined in-source with `+sve2-aes`, so the wrappers are compiled only when the backend accepts the required extension set.

## Dependencies
- Direct include dependency: `test_sve_acle.h`.
- DejaGNu directives present: `/* { dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } } */`, `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Pragma-gated architectural features: `+sve2-aes`.

## Integration Points
- The file plugs into the GCC testsuite DejaGNu harness, where `check-function-bodies` matches each block comment against the emitted AArch64 assembly for the corresponding wrapper.
- It also validates ACLE front-end naming and overload resolution between explicit and overloaded forms such as `svpmullb_pair_u64`, `svpmullb_pair`, `svpmullb_pair_n_u64`.

## Risks
- The test is tightly coupled to exact mnemonic and move-placement choices in the expected assembly (`pmullb`, `mov`), so benign backend scheduling or register-allocation changes can break it.
- Some environments are intentionally skipped, so regressions can hide in streaming-compatible builds unless related tests cover that mode elsewhere.

## Test/Build Signals
- Skip directives: `/* { dg-skip-if "" { *-*-* } { "-DSTREAMING_COMPATIBLE" } { "" } } */`.
- Final verification directives: `/* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */`.
- Observed test coverage footprint: 7 wrapper case(s) and 3 intrinsic spelling(s) in this file.
