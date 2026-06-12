# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/svwrite_lane_zt_1.c

## Purpose
Exercises lane-indexed ZT0 table writes via `svwrite_lane_zt_*`. Each wrapper writes the same source vector to four explicit table lanes so the assembler matcher can confirm `movt zt0 [idx, mul vl], zN` encoding and lane immediate handling.

## Important APIs/Data Structures
- Vector and scalar types exercised here: `uint64_t`, `svuint8_t`, `svint8_t`, `svuint16_t`, `svint16_t`, `svuint32_t`, `svint32_t`, `svuint64_t`, `svint64_t`, `svbfloat16_t`, and 3 more.
- Direct wrapper entry points declared with `PROTO`: `write_lane_zt_u8`, `write_lane_zt_s8`, `write_lane_zt_u16`, `write_lane_zt_s16`, `write_lane_zt_u32`, `write_lane_zt_s32`, `write_lane_zt_u64`, `write_lane_zt_s64`, and 4 more.
- Key ACLE calls and helper symbols: `svwrite_lane_zt`, `svuint8_t`, `sve2`, `svwrite_lane_zt_u8`, `svint8_t`, `svwrite_lane_zt_s8`, `svuint16_t`, `svwrite_lane_zt_u16`, `svint16_t`, `svwrite_lane_zt_s16`, and 16 more.
- Non-trivial assembly mnemonics referenced by the expected-body comments: `movt`.

## Control Flow
- The file contains 12 direct `PROTO` wrapper functions that each call one intrinsic sequence and then return immediately. This keeps control flow linear and exposes the intended instruction without unrelated optimizer noise.

## Dependencies
- Source includes: `test_sme2_acle.h`.
- Per-file target requirements: #pragma GCC target "+sve2,+sme-lutv2".
- The file depends on GCC understanding Arm SME2 ACLE types and intrinsics named in the source comments and call sites; without that front-end support the wrappers would not compile into the intended bodies.
- Testsuite directives embedded in comments drive how DejaGnu invokes the file, so build semantics are partly externalized into the GCC testsuite harness.

## Integration Points
- Includes `test_sme2_acle.h`, which supplies the macro harness and keeps the file plugged into the existing AArch64 SME/SME2 ACLE asm test layout.
- Calls ACLE entry points including `svwrite_lane_zt`, `svuint8_t`, `sve2`, `svwrite_lane_zt_u8`, `svint8_t`, `svwrite_lane_zt_s8`, and 20 more, linking the front-end intrinsic names to backend SME2 instruction selection.
- Adds target tuning through `#pragma GCC target "+sve2,+sme-lutv2"`, which makes the test a feature gate for optional SME2 subextensions as well as for the intrinsic lowering itself.
- Relies on DejaGnu directives in the source comments to control when the file assembles or only compiles, tying the report to GCC testsuite orchestration rather than standalone builds.

## Risks
- ZT0 tests assume the special table register is shared across wrappers; regressions in attribute handling for `__arm_in("zt0")` or `__arm_out("zt0")` would break these cases.
- Because the file is a compile-only assembly regression test, it does not execute the intrinsic at runtime and therefore cannot expose data-dependent behavioral errors on hardware.

## Test/Build Signals
- Build gating: /* { dg-do assemble { target aarch64_asm_sme-lutv2_ok } } */; /* { dg-do compile { target { ! aarch64_asm_sme-lutv2_ok } } } */.
- Verification: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }  */, so success is determined by matching emitted function bodies against the inline regex comments.
- Target features: #pragma GCC target "+sve2,+sme-lutv2".
- Primary instruction signal: the expected bodies revolve around `movt`.
