# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/gnu_vectors_2.c

## Purpose
Exercises front-end diagnostics around interoperability boundaries between GNU vector extensions and ACLE SVE vector types. The concrete surface in this file centers on svuint8_t, sve_u1, svint8_t, sve_s1, svbool_t, sve_b1, and 3 more. It is a negative testsuite unit rather than production logic: most statements intentionally trigger ACLE diagnostics that lock in overload resolution, tuple arity, predicate category, immediate-range handling, or required target state. Top free-form comments: none. Declared `dg-do` modes: none.

## Important APIs/data structures
Functions present: vector_size, f, __builtin_shuffle, __builtin_convertvector. Key ACLE entry points and vector types referenced: svuint8_t, sve_u1, svint8_t, sve_s1, svbool_t, sve_b1, sve_b2, svint32_t, svuint32_t.

## Control flow
Control flow is intentionally linear. Each helper function issues a sequence of intrinsic calls that cover too-few/too-many arguments, wrong operand categories, incompatible element types, feature-disabled cases, and one or more valid anchor calls so the overload family is fully exercised. Visible functions in this unit: vector_size, f, __builtin_shuffle, __builtin_convertvector. Structured control seen in the source: no meaningful branching or looping.

## Dependencies
Direct includes: <arm_sve.h>. Required effective targets: none. Extra compiler or target options: -msve-vector-bits=256 -flax-vector-conversions. Per-file target pragmas: none. Local include fragments referenced directly by this file: none. All units depend on GCC's AArch64 ACLE headers and DejaGnu diagnostic matching. Files that include `<arm_sme.h>` additionally depend on SME state attributes and target-feature plumbing, while bridge tests depend on `<arm_neon_sve_bridge.h>` for NEON/SVE conversion helpers.

## Integration points
The file integrates with the GCC testsuite as a compile-only ACLE contract check: the source is successful only when the front end, ACLE headers, and target-feature gating emit the exact expected diagnostics. Expected diagnostic density in this unit: 196 `dg-error`, 0 `dg-warning`, and 0 `dg-message` directives. Skip or xfail markers visible here: none.

## Risks
The diagnostics are tightly coupled to GCC's wording and to exact overload families, so header refactors can legitimately change messages while keeping semantics, forcing mass test updates.

## Test/build signals
Primary harness mode: none. Effective-target gates: none. Extra build flags: -msve-vector-bits=256 -flax-vector-conversions. Target pragmas affecting the translation unit: none. The file contains 0 `dg-final` checks, 0 expected warnings, 196 expected errors, and 0 expected note/message directives. Success is a compile-only pass whose diagnostic stream matches the embedded `dg-error`/`dg-warning`/`dg-message` expectations exactly; there is no runtime harness in this file.
