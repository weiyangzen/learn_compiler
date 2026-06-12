# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/spellcheck_3.c

## Purpose
This is a diagnostic-only spellcheck test for `tune=cortex-a57-typo`. Its purpose is to keep AArch64 target parsing and suggestion logic stable by requiring GCC to reject the bad spelling and emit the expected “did you mean …” guidance.

## Important APIs/Data Structures
- Named functions in this file: `foo`.

## Control Flow
The source contains explicit control-flow scaffolding in the form of 1 `do` block(s). Those branches are intentional: they force GCC to either preserve semantics while combining instructions or to emit a precise prologue/runtime sequence.

## Dependencies
- Function-level target attributes constrain code generation to `tune=cortex-a57-typo`.

## Integration Points
it integrates with GCC diagnostics, not code generation, by pinning exact error/message behavior.

## Risks
- Diagnostic tests are brittle to wording, quoting, and suggestion-ranking changes even when the underlying validation logic is still correct.

## Test/Build Signals
- Mode: `compile`.
- Final verification: no `dg-final` clauses in this file; the main signal is whether compilation or execution succeeds under the requested options.
