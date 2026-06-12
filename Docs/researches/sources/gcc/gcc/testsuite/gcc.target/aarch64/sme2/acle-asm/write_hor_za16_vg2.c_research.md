# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/write_hor_za16_vg2.c

## Purpose
Validates horizontal ZA tile writes for the datatype and vector grouping named in the filename. The test drives different ZA banks, row offsets, and register arithmetic so the emitted body must contain the correct `mova za*h` slice write with the expected grouped Z registers.

## Important APIs/Data Structures
- Vector and scalar types exercised here: `svint16x2_t`, `svuint16x2_t`, `svfloat16x2_t`, `svbfloat16x2_t`.
- Primary harness macros: `TEST_ZA_XN`.
- Representative generated wrapper names: `write_za16_s16_z0_0_0`, `write_za16_u16_z4_1_1`, `write_za16_f16_z28_0_w11`, `write_za16_bf16_z0_1_w12`, `write_za16_u16_z18_0_w15`, `write_za16_s16_z23_1_w12p6`, `write_za16_f16_z4_0_w12p1`, `write_za16_s16_z28_1_w12p2`, and 6 more.
- Key ACLE calls and helper symbols: `svint16x2_t`, `svwrite_hor_za16_s16_vg2`, `svuint16x2_t`, `svwrite_hor_za16_u16_vg2`, `svfloat16x2_t`, `svwrite_hor_za16_f16_vg2`, `svbfloat16x2_t`, `svwrite_hor_za16_bf16_vg2`.
- Non-trivial assembly mnemonics referenced by the expected-body comments: `mova`.

## Control Flow
- The file expands about 14 wrapper cases through the shared test macros. Each case names an expected regex block, binds fixed registers via the harness, invokes one or two intrinsic spellings, and relies on the testsuite to match the final assembly.
- Many cases deliberately perturb the slice/index operand with `+` or `-` arithmetic so the backend must choose between immediate lane fields and explicit `add`/`sub` setup before the SME2 instruction.

## Dependencies
- Source includes: `test_sme2_acle.h`.
- Per-file target requirements are inherited from the surrounding AArch64 SME2 testsuite configuration and from the shared header rather than from local `#pragma GCC target` lines.
- The file depends on GCC understanding Arm SME2 ACLE types and intrinsics named in the source comments and call sites; without that front-end support the wrappers would not compile into the intended bodies.
- Testsuite directives embedded in comments drive how DejaGnu invokes the file, so build semantics are partly externalized into the GCC testsuite harness.

## Integration Points
- Includes `test_sme2_acle.h`, which supplies the macro harness and keeps the file plugged into the existing AArch64 SME/SME2 ACLE asm test layout.
- Uses macro wrappers such as `TEST_ZA_XN` so this file participates in the shared register-allocation discipline established by the local SME2 test harness.
- Calls ACLE entry points including `svint16x2_t`, `svwrite_hor_za16_s16_vg2`, `svuint16x2_t`, `svwrite_hor_za16_u16_vg2`, `svfloat16x2_t`, `svwrite_hor_za16_f16_vg2`, and 2 more, linking the front-end intrinsic names to backend SME2 instruction selection.
- Relies on DejaGnu directives in the source comments to control when the file assembles or only compiles, tying the report to GCC testsuite orchestration rather than standalone builds.

## Risks
- The matcher is sensitive to register grouping and lane width; backend rewrites that preserve semantics but alter temporary moves may require comment regex updates.
- Because the file is a compile-only assembly regression test, it does not execute the intrinsic at runtime and therefore cannot expose data-dependent behavioral errors on hardware.

## Test/Build Signals
- Build gating: the file is assembled under the default AArch64 testsuite flow and finishes with a body-pattern check rather than a runtime execution step.
- Verification: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */, so success is determined by matching emitted function bodies against the inline regex comments.
- Primary instruction signal: the expected bodies revolve around `mova`.
