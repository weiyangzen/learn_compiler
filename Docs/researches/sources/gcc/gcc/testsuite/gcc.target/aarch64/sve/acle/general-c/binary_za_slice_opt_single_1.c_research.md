# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/binary_za_slice_opt_single_1.c

## Purpose
Exercises compile-only SME2 negative coverage for ZA slice update intrinsics, including tuple-shape checks, slice-index typing, streaming/ZA-state gating, and extension-specific variants. The concrete surface in this file centers on svbool_t, svint16_t, svint32_t, svuint32_t, svint16x2_t, svint32x2_t, and 4 more. It is a negative testsuite unit rather than production logic: most statements intentionally trigger ACLE diagnostics that lock in overload resolution, tuple arity, predicate category, immediate-range handling, or required target state. Top free-form comments: none. Declared `dg-do` modes: compile.

## Important APIs/data structures
Functions present: target, f1, __arm_inout, svadd_write_za32_vg1x2, f2, f3, f4, svadd_write_za64_vg1x2, f5, svmla_single_za16_mf8_vg2x2_fpm. Key ACLE entry points and vector types referenced: svbool_t, svint16_t, svint32_t, svuint32_t, svint16x2_t, svint32x2_t, svuint32x2_t, svint32x3_t, svuint32x3_t, svint32x4_t, svuint32x4_t, svint64x2_t, svuint64x2_t, svadd_write_za32_vg1x2, and 7 more. Tuple/vector aggregate data structures under test: svint16x2_t, svint32x2_t, svuint32x2_t, svint32x3_t, svuint32x3_t, svint32x4_t, svuint32x4_t, svint64x2_t, svuint64x2_t, svmfloat8x2_t, and 1 more. Streaming/ZA or function attributes visible in the file: __arm_streaming, __arm_inout("za"). Target pragmas used to toggle ISA availability inside the test: "+sme2", "+sme-i16i64", "+sme-f8f16".

## Control flow
Control flow is intentionally linear. Each helper function issues a sequence of intrinsic calls that cover too-few/too-many arguments, wrong operand categories, incompatible element types, feature-disabled cases, and one or more valid anchor calls so the overload family is fully exercised. Several files split the flow across multiple functions to show the same intrinsic under different function attributes, such as `__arm_streaming`, `__arm_streaming_compatible`, and `__arm_inout("za")`. Visible functions in this unit: target, f1, __arm_inout, svadd_write_za32_vg1x2, f2, f3, f4, svadd_write_za64_vg1x2, f5, svmla_single_za16_mf8_vg2x2_fpm. Structured control seen in the source: no meaningful branching or looping.

## Dependencies
Direct includes: <arm_sme.h>. Required effective targets: none. Extra compiler or target options: none. Per-file target pragmas: "+sme2", "+sme-i16i64", "+sme-f8f16". Local include fragments referenced directly by this file: none. All units depend on GCC's AArch64 ACLE headers and DejaGnu diagnostic matching. Files that include `<arm_sme.h>` additionally depend on SME state attributes and target-feature plumbing, while bridge tests depend on `<arm_neon_sve_bridge.h>` for NEON/SVE conversion helpers.

## Integration points
The file integrates with the GCC testsuite as a compile-only ACLE contract check: the source is successful only when the front end, ACLE headers, and target-feature gating emit the exact expected diagnostics. Its critical integration point is the SME function-attribute system: the ACLE builtin must see the correct streaming mode, `za` state ownership, and feature bits at the call site. Expected diagnostic density in this unit: 34 `dg-error`, 0 `dg-warning`, and 0 `dg-message` directives. Skip or xfail markers visible here: none.

## Risks
These files combine type checking with streaming/ZA-state validation, so a change in attribute propagation or target-feature naming can cause wide failures that look like type regressions but are really state-model regressions.

## Test/build signals
Primary harness mode: compile. Effective-target gates: none. Extra build flags: none. Target pragmas affecting the translation unit: "+sme2", "+sme-i16i64", "+sme-f8f16". The file contains 0 `dg-final` checks, 0 expected warnings, 34 expected errors, and 0 expected note/message directives. Success is a compile-only pass whose diagnostic stream matches the embedded `dg-error`/`dg-warning`/`dg-message` expectations exactly; there is no runtime harness in this file.
