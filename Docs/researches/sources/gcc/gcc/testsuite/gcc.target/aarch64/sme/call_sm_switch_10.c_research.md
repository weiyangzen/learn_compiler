# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/call_sm_switch_10.c

## Purpose
code-generation and ABI test for streaming-mode switches around calls and indirect calls.

## Important APIs/Data Structures
- Key intrinsics/builtins: `void`.
- Data structures: `struct callbacks`.
- Attribute surface: `streaming`, `streaming_compatible`.

## Control Flow
- Control flow is secondary to front-end validation: the functions exist mainly to trigger or suppress specific diagnostics during parsing, inlining, or type checking.

## Dependencies
- Target toggles: `#pragma GCC target "+nosme"`.
- The test depends on the AArch64 backend honoring per-function or per-file target-feature changes, which is central to the scenario being checked.

## Integration Points
- Diagnostic integration: the source is wired to exact expected diagnostics such as `s_callee (); // { dg-error "calling a streaming function requires the ISA extension 'sme'" }`, `c->s_ptr (); // { dg-error "calling a streaming function requires the ISA extension 'sme'" }`.
- External call surface: `ns_callee`, `s_callee`, `sc_callee`, `ns_ptr`, `s_ptr`, `sc_ptr`.
- Backend/runtime hooks under test: `callee`.

## Risks
- This file is sensitive to wording and timing of diagnostics; front-end refactors can make the test fail even when semantics are still mostly correct.

## Test/Build Signals
- Compiler options: `// { dg-options "" }`.
- Expected errors: 4 line(s) annotated with `dg-error`, so a successful test run requires the front end to reject the marked constructs.
