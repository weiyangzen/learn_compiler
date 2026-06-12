# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/vdot_lane_za64_s16_vg1x4.c

## Purpose
Exercises lane-based ZA dot-product intrinsics for the element, accumulator width, and vector-grouping encoded in the filename. The wrappers probe immediate slice selection, lane immediates, fallback moves for awkward register choices, and special cases like z15 preservation or FPM setup when required.

## Important APIs/Data Structures
- Vector and scalar types exercised here: `svint16x4_t`, `svint16_t`.
- Primary harness macros: `TEST_ZA_LANE`, `TEST_ZA_LANE_Z15`.
- Representative generated wrapper names: `vdot_lane_0_z0_z4_0`, `vdot_lane_w0_z0_z7_1`, `vdot_lane_w8_z28_z4_0`, `vdot_lane_w8p7_z0_z4_1`, `vdot_lane_w8p8_z0_z4_0`, `vdot_lane_w0m1_z0_z4_1`, `vdot_lane_w8_z4_z15_0`, `vdot_lane_w8_z28_z16_1`, and 2 more.
- Key ACLE calls and helper symbols: `svdot`, `svint16x4_t`, `svint16_t`, `svvdot_lane_za64_s16_vg1x4`, `svvdot_lane_za64_vg1x4`.
- Non-trivial assembly mnemonics referenced by the expected-body comments: `svdot`.

## Control Flow
- The file expands about 10 wrapper cases through the shared test macros. Each case names an expected regex block, binds fixed registers via the harness, invokes one or two intrinsic spellings, and relies on the testsuite to match the final assembly.
- Many cases deliberately perturb the slice/index operand with `+` or `-` arithmetic so the backend must choose between immediate lane fields and explicit `add`/`sub` setup before the SME2 instruction.
- Special wrapper variants isolate awkward architectural registers such as `z15`, forcing GCC either to preserve that register explicitly or to copy it into a usable temporary before the final instruction.

## Dependencies
- Source includes: `test_sme2_acle.h`.
- Per-file target requirements: #pragma GCC target "+sme-i16i64".
- The file depends on GCC understanding Arm SME2 ACLE types and intrinsics named in the source comments and call sites; without that front-end support the wrappers would not compile into the intended bodies.
- Testsuite directives embedded in comments drive how DejaGnu invokes the file, so build semantics are partly externalized into the GCC testsuite harness.

## Integration Points
- Includes `test_sme2_acle.h`, which supplies the macro harness and keeps the file plugged into the existing AArch64 SME/SME2 ACLE asm test layout.
- Uses macro wrappers such as `TEST_ZA_LANE`, `TEST_ZA_LANE_Z15` so this file participates in the shared register-allocation discipline established by the local SME2 test harness.
- Calls ACLE entry points including `svdot`, `svint16x4_t`, `svint16_t`, `svvdot_lane_za64_s16_vg1x4`, `svvdot_lane_za64_vg1x4`, linking the front-end intrinsic names to backend SME2 instruction selection.
- Adds target tuning through `#pragma GCC target "+sme-i16i64"`, which makes the test a feature gate for optional SME2 subextensions as well as for the intrinsic lowering itself.
- Relies on DejaGnu directives in the source comments to control when the file assembles or only compiles, tying the report to GCC testsuite orchestration rather than standalone builds.

## Risks
- Several wrappers reserve or spill `z15`, so the expected sequence depends on GCC preserving a fixed architectural register around the tested intrinsic.
- Because the file is a compile-only assembly regression test, it does not execute the intrinsic at runtime and therefore cannot expose data-dependent behavioral errors on hardware.

## Test/Build Signals
- Build gating: the file is assembled under the default AArch64 testsuite flow and finishes with a body-pattern check rather than a runtime execution step.
- Verification: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */, so success is determined by matching emitted function bodies against the inline regex comments.
- Target features: #pragma GCC target "+sme-i16i64".
- Primary instruction signal: the expected bodies revolve around `svdot`.
