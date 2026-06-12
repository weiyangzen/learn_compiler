# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general-c/binary_za_uint_m_1.c

## Purpose
Exercises compile-only SME2 negative coverage for unsigned or mixed-signedness ZA accumulate/update intrinsics with immediate slice constraints. The concrete surface in this file centers on svbool_t, svint8_t, svuint8_t, svint16_t, svuint16_t, svfloat16_t, and 4 more. It is a negative testsuite unit rather than production logic: most statements intentionally trigger ACLE diagnostics that lock in overload resolution, tuple arity, predicate category, immediate-range handling, or required target state. Top free-form comments: none. Declared `dg-do` modes: compile.

## Important APIs/data structures
Functions present: target, f1, __arm_inout, svsumopa_za32_m, svsumopa_za64_m, f2, f3, f4. Key ACLE entry points and vector types referenced: svbool_t, svint8_t, svuint8_t, svint16_t, svuint16_t, svfloat16_t, svsumopa_za32_m, svsumopa_za64_m, svsumopa_za64_s16_m, svsumopa_za32_s8_m. Streaming/ZA or function attributes visible in the file: __arm_streaming, __arm_inout("za"). Target pragmas used to toggle ISA availability inside the test: "arch=armv9-a+sme", "arch=armv9-a+sme-i16i64".

## Control flow
Control flow is intentionally linear. Each helper function issues a sequence of intrinsic calls that cover too-few/too-many arguments, wrong operand categories, incompatible element types, feature-disabled cases, and one or more valid anchor calls so the overload family is fully exercised. Several files split the flow across multiple functions to show the same intrinsic under different function attributes, such as `__arm_streaming`, `__arm_streaming_compatible`, and `__arm_inout("za")`. Visible functions in this unit: target, f1, __arm_inout, svsumopa_za32_m, svsumopa_za64_m, f2, f3, f4. Structured control seen in the source: no meaningful branching or looping.

## Dependencies
Direct includes: <arm_sme.h>. Required effective targets: none. Extra compiler or target options: none. Per-file target pragmas: "arch=armv9-a+sme", "arch=armv9-a+sme-i16i64". Local include fragments referenced directly by this file: none. All units depend on GCC's AArch64 ACLE headers and DejaGnu diagnostic matching. Files that include `<arm_sme.h>` additionally depend on SME state attributes and target-feature plumbing, while bridge tests depend on `<arm_neon_sve_bridge.h>` for NEON/SVE conversion helpers.

## Integration points
The file integrates with the GCC testsuite as a compile-only ACLE contract check: the source is successful only when the front end, ACLE headers, and target-feature gating emit the exact expected diagnostics. Its critical integration point is the SME function-attribute system: the ACLE builtin must see the correct streaming mode, `za` state ownership, and feature bits at the call site. Expected diagnostic density in this unit: 19 `dg-error`, 0 `dg-warning`, and 0 `dg-message` directives. Skip or xfail markers visible here: none.

## Risks
These files combine type checking with streaming/ZA-state validation, so a change in attribute propagation or target-feature naming can cause wide failures that look like type regressions but are really state-model regressions.

## Test/build signals
Primary harness mode: compile. Effective-target gates: none. Extra build flags: none. Target pragmas affecting the translation unit: "arch=armv9-a+sme", "arch=armv9-a+sme-i16i64". The file contains 0 `dg-final` checks, 0 expected warnings, 19 expected errors, and 0 expected note/message directives. Success is a compile-only pass whose diagnostic stream matches the embedded `dg-error`/`dg-warning`/`dg-message` expectations exactly; there is no runtime harness in this file.
