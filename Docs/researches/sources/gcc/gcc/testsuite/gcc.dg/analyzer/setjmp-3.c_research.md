# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/setjmp-3.c

## Purpose
This file is a GCC analyzer testsuite input for `setjmp-3.c` that targets non-local control transfer modeling. Its primary executable surface is inner, outer. DejaGnu directives constrain the scenario through dg-additional-options: -fdiagnostics-show-line-numbers -fdiagnostics-path-format=inline-events -fdiagnostics-show-caret, -fdiagnostics-add-output=sarif, dg-require-effective-target: indirect_jumps, dg-message: path, dg-final: { verify-sarif-file }, { run-sarif-pytest setjmp-3.c "setjmp-3-sarif.py" }.

## Important APIs/Data Structures
- Function definitions under test: inner, outer.
- Declared helper or external entry points: foo.
- File-scope state: env.
- GCC attributes or annotations: __pure__.
- Library or harness calls referenced in the test body: foo, longjmp.
- Included dependencies named in the file: <stddef.h>, "test-setjmp.h", "analyzer-decls.h".

## Control Flow
The control-flow anchors are inner, outer. Branching syntax present in the source includes if=3, else=1. The body stays compact and bug-oriented, with just enough branching and calls to reproduce the analyzer behavior tied to the PR or feature name. Relevant call edges include foo, longjmp.

## Dependencies
Direct textual dependencies are <stddef.h>, "test-setjmp.h", "analyzer-decls.h". It depends on the local `test-setjmp.h` shim to abstract `setjmp`-family macros across targets and test modes. It hooks into analyzer support declarations such as dump helpers and synthetic test intrinsics. Runtime-facing dependencies surfaced by calls include foo, longjmp. Build-time dependencies are encoded by directives such as dg-additional-options: -fdiagnostics-show-line-numbers -fdiagnostics-path-format=inline-events -fdiagnostics-show-caret, -fdiagnostics-add-output=sarif, dg-require-effective-target: indirect_jumps, dg-message: path, dg-final: { verify-sarif-file }, { run-sarif-pytest setjmp-3.c "setjmp-3-sarif.py" }.

## Integration Points
`setjmp-3.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-additional-options: -fdiagnostics-show-line-numbers -fdiagnostics-path-format=inline-events -fdiagnostics-show-caret, -fdiagnostics-add-output=sarif, dg-require-effective-target: indirect_jumps, dg-message: path, dg-final: { verify-sarif-file }, { run-sarif-pytest setjmp-3.c "setjmp-3-sarif.py" }. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations. It also participates in artifact-level validation, where generated SARIF or HTML output is inspected after compilation.

## Risks
Target-specific assumptions matter here; backend or ABI changes can alter whether the test remains meaningful on all configured architectures. The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics. GCC-specific attributes are part of the trigger surface: __pure__.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-additional-options: -fdiagnostics-show-line-numbers -fdiagnostics-path-format=inline-events -fdiagnostics-show-caret, -fdiagnostics-add-output=sarif, dg-require-effective-target: indirect_jumps, dg-message: path, dg-final: { verify-sarif-file }, { run-sarif-pytest setjmp-3.c "setjmp-3-sarif.py" }. Diagnostic text and path placement are part of the pass/fail condition. Post-build artifact inspection is required in addition to a successful compiler invocation. Function-level triggers for the harness are centered on inner, outer. Observed helper calls that often correspond to the checked behavior include foo, longjmp.
