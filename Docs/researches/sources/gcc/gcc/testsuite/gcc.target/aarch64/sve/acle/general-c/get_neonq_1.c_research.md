# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/get_neonq_1.c

## Purpose
Exercises compile-only checking for the Arm NEON/SVE bridge helpers that move data between 128-bit NEON vectors and SVE vectors. The concrete surface in this file centers on sve, svint8_t, sveS8, svint8x2_t, sveS8x2, svint64_t, and 2 more. It is a negative testsuite unit rather than production logic: most statements intentionally trigger ACLE diagnostics that lock in overload resolution, tuple arity, predicate category, immediate-range handling, or required target state. Top free-form comments: none. Declared `dg-do` modes: compile.

## Important APIs/data structures
Functions present: f1, svget_neonq. Key ACLE entry points and vector types referenced: sve, svint8_t, sveS8, svint8x2_t, sveS8x2, svint64_t, sveS64, svget_neonq. Tuple/vector aggregate data structures under test: svint8x2_t.

## Control flow
Control flow is intentionally linear. Each helper function issues a sequence of intrinsic calls that cover too-few/too-many arguments, wrong operand categories, incompatible element types, feature-disabled cases, and one or more valid anchor calls so the overload family is fully exercised. Visible functions in this unit: f1, svget_neonq. Structured control seen in the source: 1 explicit `return` statement(s).

## Dependencies
Direct includes: <arm_neon_sve_bridge.h>. Required effective targets: none. Extra compiler or target options: -march=armv8.2-a+sve -std=c99 -Wall -Wextra. Per-file target pragmas: none. Local include fragments referenced directly by this file: none. All units depend on GCC's AArch64 ACLE headers and DejaGnu diagnostic matching. Files that include `<arm_sme.h>` additionally depend on SME state attributes and target-feature plumbing, while bridge tests depend on `<arm_neon_sve_bridge.h>` for NEON/SVE conversion helpers.

## Integration points
The file integrates with the GCC testsuite as a compile-only ACLE contract check: the source is successful only when the front end, ACLE headers, and target-feature gating emit the exact expected diagnostics. Its critical integration point is the bridge header's mapping between fixed-width NEON vector types and scalable SVE vector types, including assignment compatibility in both directions. Expected diagnostic density in this unit: 6 `dg-error`, 0 `dg-warning`, and 0 `dg-message` directives. Skip or xfail markers visible here: none.

## Risks
Bridge tests are sensitive to ABI and type-system details across both NEON and SVE headers, so changes in either header layer can shift the visible assignment or conversion type names.

## Test/build signals
Primary harness mode: compile. Effective-target gates: none. Extra build flags: -march=armv8.2-a+sve -std=c99 -Wall -Wextra. Target pragmas affecting the translation unit: none. The file contains 0 `dg-final` checks, 0 expected warnings, 6 expected errors, and 0 expected note/message directives. Success is a compile-only pass whose diagnostic stream matches the embedded `dg-error`/`dg-warning`/`dg-message` expectations exactly; there is no runtime harness in this file.
