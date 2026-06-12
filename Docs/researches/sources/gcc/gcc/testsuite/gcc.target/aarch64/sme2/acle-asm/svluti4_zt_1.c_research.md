# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme2/acle-asm/svluti4_zt_1.c

## Purpose
Checks the ZT0 table lookup ACLE entry points for `svluti4_*_x4`. The file uses direct `PROTO` wrappers instead of helper macros so GCC must lower the lookup call into a single `luti4` instruction under the `+sme-lutv2` target feature set.

## Important APIs/Data Structures
- Vector and scalar types exercised here: `svint8x4_t`, `uint64_t`, `svuint8x2_t`, `svuint8x4_t`.
- Direct wrapper entry points declared with `PROTO`: `luti4_zt_u8_x4`, `luti4_zt_s8_x4`.
- Key ACLE calls and helper symbols: `svint8x4_t`, `svluti4_zt_s8_x4`, `svuint8x2_t`, `sve2`, `svuint8x4_t`, `svluti4_zt_u8_x4`.
- Non-trivial assembly mnemonics referenced by the expected-body comments: `luti4`.

## Control Flow
- The file contains 2 direct `PROTO` wrapper functions that each call one intrinsic sequence and then return immediately. This keeps control flow linear and exposes the intended instruction without unrelated optimizer noise.

## Dependencies
- Source includes: `test_sme2_acle.h`.
- Per-file target requirements: #pragma GCC target "+sve2,+sme-lutv2".
- The file depends on GCC understanding Arm SME2 ACLE types and intrinsics named in the source comments and call sites; without that front-end support the wrappers would not compile into the intended bodies.
- Testsuite directives embedded in comments drive how DejaGnu invokes the file, so build semantics are partly externalized into the GCC testsuite harness.

## Integration Points
- Includes `test_sme2_acle.h`, which supplies the macro harness and keeps the file plugged into the existing AArch64 SME/SME2 ACLE asm test layout.
- Calls ACLE entry points including `svint8x4_t`, `svluti4_zt_s8_x4`, `svuint8x2_t`, `sve2`, `svuint8x4_t`, `svluti4_zt_u8_x4`, linking the front-end intrinsic names to backend SME2 instruction selection.
- Adds target tuning through `#pragma GCC target "+sve2,+sme-lutv2"`, which makes the test a feature gate for optional SME2 subextensions as well as for the intrinsic lowering itself.
- Relies on DejaGnu directives in the source comments to control when the file assembles or only compiles, tying the report to GCC testsuite orchestration rather than standalone builds.

## Risks
- ZT0 tests assume the special table register is shared across wrappers; regressions in attribute handling for `__arm_in("zt0")` or `__arm_out("zt0")` would break these cases.
- Because the file is a compile-only assembly regression test, it does not execute the intrinsic at runtime and therefore cannot expose data-dependent behavioral errors on hardware.

## Test/Build Signals
- Build gating: /* { dg-do assemble { target aarch64_asm_sme-lutv2_ok } } */; /* { dg-do compile { target { ! aarch64_asm_sme-lutv2_ok } } } */.
- Verification: /* { dg-final { check-function-bodies "**" "" "-DCHECK_ASM" } }  */, so success is determined by matching emitted function bodies against the inline regex comments.
- Target features: #pragma GCC target "+sve2,+sme-lutv2".
- Primary instruction signal: the expected bodies revolve around `luti4`.
