# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/inc_dec_pat_1.c

## Purpose
Exercises compile-only checking for pattern-based increment/decrement intrinsics with both `svpattern` and factor immediates. The concrete surface in this file centers on svpattern, svbool_t, svint8_t, svuint8_t, svint16_t, svuint16_t, and 4 more. It is a negative testsuite unit rather than production logic: most statements intentionally trigger ACLE diagnostics that lock in overload resolution, tuple arity, predicate category, immediate-range handling, or required target state. Top free-form comments: none. Declared `dg-do` modes: none.

## Important APIs/data structures
Functions present: test, svqincb_pat. Key ACLE entry points and vector types referenced: svpattern, svbool_t, svint8_t, svuint8_t, svint16_t, svuint16_t, svint32_t, svuint32_t, svint64_t, svuint64_t, svqincb_pat.

## Control flow
Control flow is intentionally linear. Each helper function issues a sequence of intrinsic calls that cover too-few/too-many arguments, wrong operand categories, incompatible element types, feature-disabled cases, and one or more valid anchor calls so the overload family is fully exercised. The sequence usually walks from argument-count failures into constant-expression failures and then through in-range/out-of-range immediate examples, making the source itself a table of expected front-end decisions. Visible functions in this unit: test, svqincb_pat. Structured control seen in the source: no meaningful branching or looping.

## Dependencies
Direct includes: <arm_sve.h>. Required effective targets: none. Extra compiler or target options: none. Per-file target pragmas: none. Local include fragments referenced directly by this file: none. All units depend on GCC's AArch64 ACLE headers and DejaGnu diagnostic matching. Files that include `<arm_sme.h>` additionally depend on SME state attributes and target-feature plumbing, while bridge tests depend on `<arm_neon_sve_bridge.h>` for NEON/SVE conversion helpers.

## Integration points
The file integrates with the GCC testsuite as a compile-only ACLE contract check: the source is successful only when the front end, ACLE headers, and target-feature gating emit the exact expected diagnostics. Expected diagnostic density in this unit: 21 `dg-error`, 0 `dg-warning`, and 0 `dg-message` directives. Skip or xfail markers visible here: none.

## Risks
The tests rely on integer constant expression recognition and precise range text. Any front-end change in constant folding, enum handling, or range formatter output can invalidate expected diagnostics.

## Test/build signals
Primary harness mode: none. Effective-target gates: none. Extra build flags: none. Target pragmas affecting the translation unit: none. The file contains 0 `dg-final` checks, 0 expected warnings, 21 expected errors, and 0 expected note/message directives. Success is a compile-only pass whose diagnostic stream matches the embedded `dg-error`/`dg-warning`/`dg-message` expectations exactly; there is no runtime harness in this file.
