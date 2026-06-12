# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/uzpq_bf16_x2.c

## Purpose
Validates quad-element unzip ACLE helpers (`svuzpq*`) for the element type encoded in the filename. The wrappers check that grouped input vectors become a single `uzp` on `.q` lanes, including cases that synthesize tuples with `svcreate2`/`svget2` and therefore stress tuple formation codegen.

## Important APIs/Data Structures
- Vector and scalar types exercised here: `svbfloat16x2_t`.
- Primary harness macros: `TEST_XN`.
- Representative generated wrapper names: `uzpq_z0_z0`, `uzpq_z0_z4`, `uzpq_z4_z18`, `uzpq_z18_z23`, `uzpq_z23_z28`, `uzpq_z28_z0`, `uzpq_z28_z0_z23`, `uzpq_z28_z5_z19`.
- Key ACLE calls and helper symbols: `svbfloat16x2_t`, `svuzpq_bf16_x2`, `svuzpq`, `svcreate2`, `svget2`.
- Non-trivial assembly mnemonics referenced by the expected-body comments: `uzp`.

## Control Flow
- The file expands about 8 wrapper cases through the shared test macros. Each case names an expected regex block, binds fixed registers via the harness, invokes one or two intrinsic spellings, and relies on the testsuite to match the final assembly.
- Some cases build tuple inputs from extracted lanes before issuing the main intrinsic, which verifies that tuple-construction helpers still feed the same final instruction pattern.

## Dependencies
- Source includes: `test_sme2_acle.h`.
- Per-file target requirements are inherited from the surrounding AArch64 SME2 testsuite configuration and from the shared header rather than from local `#pragma GCC target` lines.
- The file depends on GCC understanding Arm SME2 ACLE types and intrinsics named in the source comments and call sites; without that front-end support the wrappers would not compile into the intended bodies.
- Testsuite directives embedded in comments drive how DejaGnu invokes the file, so build semantics are partly externalized into the GCC testsuite harness.

## Integration Points
- Includes `test_sme2_acle.h`, which supplies the macro harness and keeps the file plugged into the existing AArch64 SME/SME2 ACLE asm test layout.
- Uses macro wrappers such as `TEST_XN` so this file participates in the shared register-allocation discipline established by the local SME2 test harness.
- Calls ACLE entry points including `svbfloat16x2_t`, `svuzpq_bf16_x2`, `svuzpq`, `svcreate2`, `svget2`, linking the front-end intrinsic names to backend SME2 instruction selection.
- Relies on DejaGnu directives in the source comments to control when the file assembles or only compiles, tying the report to GCC testsuite orchestration rather than standalone builds.

## Risks
- The file already documents a big-endian fragility through `xfail aarch64_big_endian`, so tuple-lane ordering is known to be architecture-endian sensitive.
- Because the file is a compile-only assembly regression test, it does not execute the intrinsic at runtime and therefore cannot expose data-dependent behavioral errors on hardware.

## Test/Build Signals
- Build gating: the file is assembled under the default AArch64 testsuite flow and finishes with a body-pattern check rather than a runtime execution step.
- Verification: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } } */, so success is determined by matching emitted function bodies against the inline regex comments.
- Primary instruction signal: the expected bodies revolve around `uzp`.
- Known exception: at least one pattern is marked `xfail aarch64_big_endian`, so the test intentionally tolerates a backend-specific endian discrepancy.
