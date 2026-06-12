# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/lut_1.c

## Purpose
Exercises compile-only checking for LUT lookup intrinsics, including `+lut` feature gating and accepted source/result domains. The concrete surface in this file centers on sve2, svfloat16_t, svfloat16x2_t, svuint8_t, svuint16_t, svuint16x2_t, and 4 more. It is a negative testsuite unit rather than production logic: most statements intentionally trigger ACLE diagnostics that lock in overload resolution, tuple arity, predicate category, immediate-range handling, or required target state. Top free-form comments: none. Declared `dg-do` modes: compile.

## Important APIs/data structures
Functions present: target, test, svluti2_lane, svluti4_lane. Key ACLE entry points and vector types referenced: sve2, svfloat16_t, svfloat16x2_t, svuint8_t, svuint16_t, svuint16x2_t, svint8_t, svint16_t, svint16x2_t, svbfloat16_t, svbfloat16x2_t, svluti2_lane, svluti4_lane. Tuple/vector aggregate data structures under test: svfloat16x2_t, svuint16x2_t, svint16x2_t, svbfloat16x2_t. Target pragmas used to toggle ISA availability inside the test: "arch=armv9.2-a+sve2+lut".

## Control flow
Control flow is intentionally linear. Each helper function issues a sequence of intrinsic calls that cover too-few/too-many arguments, wrong operand categories, incompatible element types, feature-disabled cases, and one or more valid anchor calls so the overload family is fully exercised. Visible functions in this unit: target, test, svluti2_lane, svluti4_lane. Structured control seen in the source: no meaningful branching or looping.

## Dependencies
Direct includes: <arm_sve.h>. Required effective targets: none. Extra compiler or target options: none. Per-file target pragmas: "arch=armv9.2-a+sve2+lut". Local include fragments referenced directly by this file: none. All units depend on GCC's AArch64 ACLE headers and DejaGnu diagnostic matching. Files that include `<arm_sme.h>` additionally depend on SME state attributes and target-feature plumbing, while bridge tests depend on `<arm_neon_sve_bridge.h>` for NEON/SVE conversion helpers.

## Integration points
The file integrates with the GCC testsuite as a compile-only ACLE contract check: the source is successful only when the front end, ACLE headers, and target-feature gating emit the exact expected diagnostics. Expected diagnostic density in this unit: 0 `dg-error`, 0 `dg-warning`, and 0 `dg-message` directives. Skip or xfail markers visible here: none.

## Risks
The main risk is brittleness of negative tests: they intentionally encode exact failure modes, so benign improvements to diagnostics or overload priority can require synchronized updates.

## Test/build signals
Primary harness mode: compile. Effective-target gates: none. Extra build flags: none. Target pragmas affecting the translation unit: "arch=armv9.2-a+sve2+lut". The file contains 0 `dg-final` checks, 0 expected warnings, 0 expected errors, and 0 expected note/message directives. Success is a compile-only pass whose diagnostic stream matches the embedded `dg-error`/`dg-warning`/`dg-message` expectations exactly; there is no runtime harness in this file.
