# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/sudot_za32_s8_vg1x4.c

## Purpose
Exercises ZA dot-product intrinsics for the signedness and vector grouping encoded in the filename. The file mixes tuple, single-vector, offset, and misaligned-register cases so the emitted bodies prove that GCC chooses the intended SME2 dot instruction and handles slice arithmetic in registers.

## Important APIs/Data Structures
- Vector and scalar types exercised here: `svint8x4_t`, `svint8_t`.
- Primary harness macros: `TEST_ZA_XN`, `TEST_ZA_SINGLE`, `TEST_ZA_SINGLE_Z15`.
- Representative generated wrapper names: `dot_0_z0_z4`, `dot_w0_z0_z4`, `dot_w8_z4_z0`, `dot_w8_z0_z18`, `dot_w8_z18_z0`, `dot_w8_z0_z23`, `dot_w8_z23_z0`, `dot_w8_z4_z28`, and 18 more.
- Key ACLE calls and helper symbols: `svint8x4_t`, `svsudot_za32_s8_vg1x4`, `svreinterpret_u8`, `svsudot_za32_vg1x4`, `svint8_t`, `svsudot_single_za32_s8_vg1x4`.
- Non-trivial assembly mnemonics referenced by the expected-body comments: `usdot`, `sudot`.

## Control Flow
- The file expands about 26 wrapper cases through the shared test macros. Each case names an expected regex block, binds fixed registers via the harness, invokes one or two intrinsic spellings, and relies on the testsuite to match the final assembly.
- Many cases deliberately perturb the slice/index operand with `+` or `-` arithmetic so the backend must choose between immediate lane fields and explicit `add`/`sub` setup before the SME2 instruction.
- Special wrapper variants isolate awkward architectural registers such as `z15`, forcing GCC either to preserve that register explicitly or to copy it into a usable temporary before the final instruction.

## Dependencies
- Source includes: `test_sme2_acle.h`.
- Per-file target requirements are inherited from the surrounding AArch64 SME2 testsuite configuration and from the shared header rather than from local `#pragma GCC target` lines.
- The file depends on GCC understanding Arm SME2 ACLE types and intrinsics named in the source comments and call sites; without that front-end support the wrappers would not compile into the intended bodies.
- Testsuite directives embedded in comments drive how DejaGnu invokes the file, so build semantics are partly externalized into the GCC testsuite harness.

## Integration Points
- Includes `test_sme2_acle.h`, which supplies the macro harness and keeps the file plugged into the existing AArch64 SME/SME2 ACLE asm test layout.
- Uses macro wrappers such as `TEST_ZA_XN`, `TEST_ZA_SINGLE`, `TEST_ZA_SINGLE_Z15` so this file participates in the shared register-allocation discipline established by the local SME2 test harness.
- Calls ACLE entry points including `svint8x4_t`, `svsudot_za32_s8_vg1x4`, `svreinterpret_u8`, `svsudot_za32_vg1x4`, `svint8_t`, `svsudot_single_za32_s8_vg1x4`, linking the front-end intrinsic names to backend SME2 instruction selection.
- Relies on DejaGnu directives in the source comments to control when the file assembles or only compiles, tying the report to GCC testsuite orchestration rather than standalone builds.

## Risks
- Some cases intentionally accept broad regex matches and delegate exact validation of misaligned register groups to the assembler, which weakens the C-side regression signal.
- Several wrappers reserve or spill `z15`, so the expected sequence depends on GCC preserving a fixed architectural register around the tested intrinsic.
- Because the file is a compile-only assembly regression test, it does not execute the intrinsic at runtime and therefore cannot expose data-dependent behavioral errors on hardware.

## Test/Build Signals
- Build gating: the file is assembled under the default AArch64 testsuite flow and finishes with a body-pattern check rather than a runtime execution step.
- Verification: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */, so success is determined by matching emitted function bodies against the inline regex comments.
- Primary instruction signal: the expected bodies revolve around `usdot`, `sudot`.
