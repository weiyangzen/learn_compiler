# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/streaming_mode_1.c

## Purpose
type system and diagnostic test for streaming and streaming-compatible attributes.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`, `__arm_streaming`, `__arm_streaming_compatible`.
- Data structures: `struct s`.
- Attribute surface: `streaming_compatible`, `streaming`, `streaming, arm::streaming_compatible`, `streaming_compatible, arm::streaming`, `__arm_streaming`, `__arm_streaming_compatible`.

## Control Flow
- Control flow is secondary to front-end validation: the functions exist mainly to trigger or suppress specific diagnostics during parsing, inlining, or type checking.

## Dependencies
- Dependencies are mostly implicit in the GCC testsuite harness and the AArch64 SME-enabled target configuration.

## Integration Points
- Diagnostic integration: the source is wired to exact expected diagnostics such as `void sc_a (); // { dg-error "conflicting types" "PR122483" { xfail *-*-* } }`, `void sc_b () [[arm::streaming_compatible]]; // { dg-error "conflicting types" }`, `void contradiction_1 () [[arm::streaming, arm::streaming_compatible]]; // { dg-warning "conflicts with attribute" }`, `void contradiction_2 () [[arm::streaming_compatible, arm::streaming]]; // { dg-warning "conflicts with attribute" }`.
- External call surface: `sc_a`, `sc_b`, `sc_c`, `sc_d`, `sc_e`, `s_a`, `s_b`, `s_c`, plus other declarations.

## Risks
- This file is sensitive to wording and timing of diagnostics; front-end refactors can make the test fail even when semantics are still mostly correct.

## Test/Build Signals
- Compiler options: `// { dg-options "" }`.
- Expected errors: 28 line(s) annotated with `dg-error`, so a successful test run requires the front end to reject the marked constructs.
- Expected warnings: 11 line(s) annotated with `dg-warning`.
