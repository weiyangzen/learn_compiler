# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/readz_ver_za128.c

## Purpose
This file is a GCC AArch64 SME2 ACLE assembly test for vertical ZA tile read. It defines 19 focused test cases that call svreadz_ver_za128_bf16, svreadz_ver_za128_f16, svreadz_ver_za128_f32, svreadz_ver_za128_f64 and then checks that compilation lowers them to the expected add, mov, movaz, sub patterns over single-vector forms using 128-bit elements. The file adds `#pragma GCC target "+sme2p1"` to enable the required feature set.

## Important APIs/Data Structures
- ACLE intrinsics under test: svreadz_ver_za128_bf16, svreadz_ver_za128_f16, svreadz_ver_za128_f32, svreadz_ver_za128_f64, svreadz_ver_za128_mf8, svreadz_ver_za128_s16, svreadz_ver_za128_s32, svreadz_ver_za128_s64, svreadz_ver_za128_s8, svreadz_ver_za128_u16, svreadz_ver_za128_u32, svreadz_ver_za128_u64, svreadz_ver_za128_u8.
- Test harness macros used: TEST_READ_ZA; these macros synthesize wrapper functions whose bodies are matched by `check-function-bodies` comments.
- Key expected instructions: add, mov, movaz, sub; surrounding `mov`, `add`, or `sub` setup is part of the acceptance criteria when present.
- Data-structure focus: single-vector SVE/SME value types mapped directly to one architectural destination register.

## Control Flow
- Each `TEST_*` macro expands to a tiny wrapper that evaluates one intrinsic call and immediately returns the result; there is no runtime branching beyond whatever address or register shuffling the compiler introduces.
- The wrappers vary immediate indices, base tile numbers, and offset expressions so the matcher can distinguish direct encodings from fallback sequences that require `mov`, `add`, or `sub` before `movaz`.
- Several cases intentionally target awkward destination registers, forcing the compiler to materialize temporaries and move results into architecturally legal tuple layouts.
- Representative wrapper labels in this file include readz_za128_s8_0_0, readz_za128_s8_0_1, readz_za128_s8_0_w0, readz_za128_s8_0_w0p1.

## Dependencies
- Local dependency: `test_sme2_acle.h`, which supplies the `TEST_*` macro definitions and the ACLE type aliases referenced in each wrapper.
- Target feature dependency: `#pragma GCC target "+sme2p1"` requests the architectural extension needed by the intrinsic lowering path.
- DejaGnu dependency: `dg-final { check-function-bodies ... }` drives regex matching against generated assembly.

## Integration Points
- Front-end integration: the C parser and AArch64 ACLE builtin mapping must recognize every intrinsic in this file and assign the correct tuple or vector type.
- Middle-end/back-end integration: register allocation and AArch64 SME2 instruction selection must preserve tuple grouping, tile indices, and predicate/register constraints while still producing the regex-matched instruction sequence.
- SME2 ZA integration point: the compiler must map ACLE ZA read builtins onto `movaz` with the correct horizontal, vertical, or implicit-`za` slice syntax and legal immediate ranges.

## Risks
- These tests are regex-based assembly checks, so they can miss semantic problems that still happen to print the same mnemonic sequence, and they can also fail on benign scheduler or register-allocation changes if the regexes are too tight.
- The highest regression risk is off-by-one handling in tile-slice offsets or choosing the wrong ZA orientation (`h` vs `v`) when folding constant additions into the `movaz` index.
- Awkward destination register cases depend on register shuffles remaining legal; backend changes around tuple move legalization are likely to surface here first.

## Test/Build Signals
- Primary signal: `check-function-bodies` validates 19 wrapper functions against regexes that require add, mov, movaz, sub.
- Build mode signal: the file relies on default compilation plus the final assembly-body matcher.
- Feature signal: the file locally requests `+sme2p1`, so successful assembly implies the toolchain advertises that extension path.
- Coverage signal: immediate, register, incremented, decremented, and awkward tuple-placement cases are all present, so regressions in constant-folding versus temporary materialization should be visible.
