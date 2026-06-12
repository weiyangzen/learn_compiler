# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/unpk_u32_x4.c

## Purpose
Validates SME2 unpack intrinsics that widen narrow element groups into wider result tuples. The test covers both straightforward aligned register groups and awkward destinations that force GCC to insert register moves around the expected `sunpk` or `uunpk` instruction.

## Important APIs/Data Structures
- Vector and scalar types exercised here: `svuint64x4_t`, `svuint32x2_t`.
- Primary harness macros: `TEST_DUAL_XN`.
- Representative generated wrapper names: `unpk_z0_z4`, `unpk_z4_z0`, `unpk_z4_z18`, `unpk_z28_z23`, `unpk_z23_z28`, `unpk_z23_z18`, `unpk_z28_z4`.
- Key ACLE calls and helper symbols: `svuint64x4_t`, `svuint32x2_t`, `svunpk_u64_u32_x4`, `svunpk_u64`.
- Non-trivial assembly mnemonics referenced by the expected-body comments: `uunpk`.

## Control Flow
- The file expands about 7 wrapper cases through the shared test macros. Each case names an expected regex block, binds fixed registers via the harness, invokes one or two intrinsic spellings, and relies on the testsuite to match the final assembly.

## Dependencies
- Source includes: `test_sme2_acle.h`.
- Per-file target requirements are inherited from the surrounding AArch64 SME2 testsuite configuration and from the shared header rather than from local `#pragma GCC target` lines.
- The file depends on GCC understanding Arm SME2 ACLE types and intrinsics named in the source comments and call sites; without that front-end support the wrappers would not compile into the intended bodies.
- Testsuite directives embedded in comments drive how DejaGnu invokes the file, so build semantics are partly externalized into the GCC testsuite harness.

## Integration Points
- Includes `test_sme2_acle.h`, which supplies the macro harness and keeps the file plugged into the existing AArch64 SME/SME2 ACLE asm test layout.
- Uses macro wrappers such as `TEST_DUAL_XN` so this file participates in the shared register-allocation discipline established by the local SME2 test harness.
- Calls ACLE entry points including `svuint64x4_t`, `svuint32x2_t`, `svunpk_u64_u32_x4`, `svunpk_u64`, linking the front-end intrinsic names to backend SME2 instruction selection.
- Relies on DejaGnu directives in the source comments to control when the file assembles or only compiles, tying the report to GCC testsuite orchestration rather than standalone builds.

## Risks
- The matcher is sensitive to register grouping and lane width; backend rewrites that preserve semantics but alter temporary moves may require comment regex updates.
- Because the file is a compile-only assembly regression test, it does not execute the intrinsic at runtime and therefore cannot expose data-dependent behavioral errors on hardware.

## Test/Build Signals
- Build gating: the file is assembled under the default AArch64 testsuite flow and finishes with a body-pattern check rather than a runtime execution step.
- Verification: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */, so success is determined by matching emitted function bodies against the inline regex comments.
- Primary instruction signal: the expected bodies revolve around `uunpk`.
