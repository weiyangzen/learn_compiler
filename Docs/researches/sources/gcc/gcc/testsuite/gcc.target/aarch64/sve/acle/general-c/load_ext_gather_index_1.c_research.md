# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/load_ext_gather_index_1.c

## Purpose
Exercises compile-only checking for sign- or zero-extending gather-by-index loads. The concrete surface in this file centers on svbool_t, svint8_t, svint16_t, svint32_t, svuint32_t, svfloat32_t, and 4 more. It is a negative testsuite unit rather than production logic: most statements intentionally trigger ACLE diagnostics that lock in overload resolution, tuple arity, predicate category, immediate-range handling, or required target state. Top free-form comments: none. Declared `dg-do` modes: compile.

## Important APIs/data structures
Functions present: f1, svld1sh_gather_index, svld1sh_gather_index_u32. Key ACLE entry points and vector types referenced: svbool_t, svint8_t, svint16_t, svint32_t, svuint32_t, svfloat32_t, svint64_t, svuint64_t, svfloat64_t, svld1sh_gather_index, svld1q, svld1sh_gather_index_u32, svld1sh_gather_s32index_u32.

## Control flow
Control flow is intentionally linear. Each helper function issues a sequence of intrinsic calls that cover too-few/too-many arguments, wrong operand categories, incompatible element types, feature-disabled cases, and one or more valid anchor calls so the overload family is fully exercised. Visible functions in this unit: f1, svld1sh_gather_index, svld1sh_gather_index_u32. Structured control seen in the source: no meaningful branching or looping.

## Dependencies
Direct includes: <arm_sve.h>. Required effective targets: none. Extra compiler or target options: -std=c99 -Wpointer-sign. Per-file target pragmas: none. Local include fragments referenced directly by this file: none. All units depend on GCC's AArch64 ACLE headers and DejaGnu diagnostic matching. Files that include `<arm_sme.h>` additionally depend on SME state attributes and target-feature plumbing, while bridge tests depend on `<arm_neon_sve_bridge.h>` for NEON/SVE conversion helpers.

## Integration points
The file integrates with the GCC testsuite as a compile-only ACLE contract check: the source is successful only when the front end, ACLE headers, and target-feature gating emit the exact expected diagnostics. Expected diagnostic density in this unit: 14 `dg-error`, 1 `dg-warning`, and 0 `dg-message` directives. Skip or xfail markers visible here: none.

## Risks
Load-family overloads are especially broad; adding a new overload or changing pointer-element validation order can move which diagnostic fires first, breaking regex expectations.

## Test/build signals
Primary harness mode: compile. Effective-target gates: none. Extra build flags: -std=c99 -Wpointer-sign. Target pragmas affecting the translation unit: none. The file contains 0 `dg-final` checks, 1 expected warnings, 14 expected errors, and 0 expected note/message directives. Success is a compile-only pass whose diagnostic stream matches the embedded `dg-error`/`dg-warning`/`dg-message` expectations exactly; there is no runtime harness in this file.
