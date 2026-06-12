# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/dot_za_slice_lane_2.c

## Purpose
Exercises compile-only SME lane-dot coverage, validating streaming mode, ZA ownership, tuple shapes, immediate lane bounds, and feature gates like SME F8/F16/F32. The concrete surface in this file centers on svbool_t, svint8_t, svuint8_t, svint16_t, svuint16_t, svint32_t, and 4 more. It is a negative testsuite unit rather than production logic: most statements intentionally trigger ACLE diagnostics that lock in overload resolution, tuple arity, predicate category, immediate-range handling, or required target state. Top free-form comments: none. Declared `dg-do` modes: compile.

## Important APIs/data structures
Functions present: target, f1, __arm_inout, svdot_lane_za32_vg1x4, f2, f3, f4, svdot_lane_za64_vg1x4. Key ACLE entry points and vector types referenced: svbool_t, svint8_t, svuint8_t, svint16_t, svuint16_t, svint32_t, svuint32_t, svint8x4_t, svuint8x4_t, svint16x2_t, svuint16x2_t, svint16x3_t, svuint16x3_t, svint16x4_t, and 10 more. Tuple/vector aggregate data structures under test: svint8x4_t, svuint8x4_t, svint16x2_t, svuint16x2_t, svint16x3_t, svuint16x3_t, svint16x4_t, svuint16x4_t, svint32x4_t, svuint32x4_t, and 2 more. Streaming/ZA or function attributes visible in the file: __arm_streaming, __arm_inout("za"). Target pragmas used to toggle ISA availability inside the test: "+sme2", "+sme-i16i64".

## Control flow
Control flow is intentionally linear. Each helper function issues a sequence of intrinsic calls that cover too-few/too-many arguments, wrong operand categories, incompatible element types, feature-disabled cases, and one or more valid anchor calls so the overload family is fully exercised. Several files split the flow across multiple functions to show the same intrinsic under different function attributes, such as `__arm_streaming`, `__arm_streaming_compatible`, and `__arm_inout("za")`. Visible functions in this unit: target, f1, __arm_inout, svdot_lane_za32_vg1x4, f2, f3, f4, svdot_lane_za64_vg1x4. Structured control seen in the source: no meaningful branching or looping.

## Dependencies
Direct includes: <arm_sme.h>. Required effective targets: none. Extra compiler or target options: none. Per-file target pragmas: "+sme2", "+sme-i16i64". Local include fragments referenced directly by this file: none. All units depend on GCC's AArch64 ACLE headers and DejaGnu diagnostic matching. Files that include `<arm_sme.h>` additionally depend on SME state attributes and target-feature plumbing, while bridge tests depend on `<arm_neon_sve_bridge.h>` for NEON/SVE conversion helpers.

## Integration points
The file integrates with the GCC testsuite as a compile-only ACLE contract check: the source is successful only when the front end, ACLE headers, and target-feature gating emit the exact expected diagnostics. Its critical integration point is the SME function-attribute system: the ACLE builtin must see the correct streaming mode, `za` state ownership, and feature bits at the call site. Expected diagnostic density in this unit: 30 `dg-error`, 0 `dg-warning`, and 0 `dg-message` directives. Skip or xfail markers visible here: none.

## Risks
These files combine type checking with streaming/ZA-state validation, so a change in attribute propagation or target-feature naming can cause wide failures that look like type regressions but are really state-model regressions.

## Test/build signals
Primary harness mode: compile. Effective-target gates: none. Extra build flags: none. Target pragmas affecting the translation unit: "+sme2", "+sme-i16i64". The file contains 0 `dg-final` checks, 0 expected warnings, 30 expected errors, and 0 expected note/message directives. Success is a compile-only pass whose diagnostic stream matches the embedded `dg-error`/`dg-warning`/`dg-message` expectations exactly; there is no runtime harness in this file.
