# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/whilegt_c16.c

## Purpose
Validates multi-predicate while-comparison ACLE helpers. Each wrapper compares explicit signed and unsigned entry points with the overloaded form, while also checking immediate VL multipliers, zero constants, and register allocation for the `while*` or alias instruction chosen by GCC.

## Important APIs/Data Structures
- Vector and scalar types exercised here: `int64_t`, `uint64_t`.
- Primary harness macros: `TEST_COMPARE_S_C`.
- Representative generated wrapper names: `whilegt_pn0_rr_2_s64`, `whilegt_pn7_rr_4_s64`, `whilegt_pn8_rr_2_s64`, `whilegt_pn15_rr_4_s64`, `whilegt_pn8_0r_2_s64`, `whilegt_pn8_5r_4_s64`, `whilegt_pn8_r0_2_s64`, `whilegt_pn15_r5_4_s64`, and 4 more.
- Key ACLE calls and helper symbols: `svwhilegt_c16_s64`, `svwhilegt_c16`, `svwhilegt_c16_u64`.
- Non-trivial assembly mnemonics referenced by the expected-body comments: `whilegt`, `whilehi`.

## Control Flow
- The file expands about 12 wrapper cases through the shared test macros. Each case names an expected regex block, binds fixed registers via the harness, invokes one or two intrinsic spellings, and relies on the testsuite to match the final assembly.

## Dependencies
- Source includes: `test_sme2_acle.h`.
- Per-file target requirements are inherited from the surrounding AArch64 SME2 testsuite configuration and from the shared header rather than from local `#pragma GCC target` lines.
- The file depends on GCC understanding Arm SME2 ACLE types and intrinsics named in the source comments and call sites; without that front-end support the wrappers would not compile into the intended bodies.
- Testsuite directives embedded in comments drive how DejaGnu invokes the file, so build semantics are partly externalized into the GCC testsuite harness.

## Integration Points
- Includes `test_sme2_acle.h`, which supplies the macro harness and keeps the file plugged into the existing AArch64 SME/SME2 ACLE asm test layout.
- Uses macro wrappers such as `TEST_COMPARE_S_C` so this file participates in the shared register-allocation discipline established by the local SME2 test harness.
- Calls ACLE entry points including `svwhilegt_c16_s64`, `svwhilegt_c16`, `svwhilegt_c16_u64`, linking the front-end intrinsic names to backend SME2 instruction selection.
- Relies on DejaGnu directives in the source comments to control when the file assembles or only compiles, tying the report to GCC testsuite orchestration rather than standalone builds.

## Risks
- These tests focus on emitted compare-predicate mnemonics rather than runtime predicate contents, so ABI or overload issues outside the matched body could escape detection.
- Because the file is a compile-only assembly regression test, it does not execute the intrinsic at runtime and therefore cannot expose data-dependent behavioral errors on hardware.

## Test/Build Signals
- Build gating: the file is assembled under the default AArch64 testsuite flow and finishes with a body-pattern check rather than a runtime execution step.
- Verification: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */, so success is determined by matching emitted function bodies against the inline regex comments.
- Primary instruction signal: the expected bodies revolve around `whilegt`, `whilehi`.
