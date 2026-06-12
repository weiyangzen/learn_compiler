# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/streaming_mode_3.c

## Purpose
type system and diagnostic test for streaming and streaming-compatible attributes.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`.
- Attribute surface: `streaming_compatible`, `streaming`.

## Control Flow
- Control flow is secondary to front-end validation: the functions exist mainly to trigger or suppress specific diagnostics during parsing, inlining, or type checking.

## Dependencies
- Target toggles: `#pragma GCC target "+nosme"`, `#pragma GCC target "+sme"`, `#pragma GCC target "+sme"`, `#pragma GCC target "+nosme"`, `#pragma GCC target "+sme"`, `#pragma GCC target "+nosme"`, `#pragma GCC target "+sme"`, `#pragma GCC target "+nosme"`.
- The test depends on the AArch64 backend honoring per-function or per-file target-feature changes, which is central to the scenario being checked.

## Integration Points
- Diagnostic integration: the source is wired to exact expected diagnostics such as `void s_a () [[arm::streaming]] {} // { dg-error "streaming functions require the ISA extension 'sme'" }`, `void s_b () [[arm::streaming]] {} // { dg-error "streaming functions require the ISA extension 'sme'" }`.
- External call surface: `ns_e`, `ns_j`.

## Risks
- This file is sensitive to wording and timing of diagnostics; front-end refactors can make the test fail even when semantics are still mostly correct.

## Test/Build Signals
- Compiler options: `// { dg-options "" }`.
- Expected errors: 4 line(s) annotated with `dg-error`, so a successful test run requires the front end to reject the marked constructs.
