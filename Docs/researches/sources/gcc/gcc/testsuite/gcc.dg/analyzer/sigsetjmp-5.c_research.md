# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/sigsetjmp-5.c

## Purpose
This file is a GCC analyzer testsuite input for `sigsetjmp-5.c` that targets non-local control transfer modeling. Its primary executable surface is inner, outer. DejaGnu directives constrain the scenario through dg-require-effective-target: sigsetjmp, dg-warning: 'siglongjmp' called after enclosing function of 'sigsetjmp' has returned, dg-message: 'sigsetjmp' called here.

## Important APIs/Data Structures
- Function definitions under test: inner, outer.
- File-scope state: env.
- Library or harness calls referenced in the test body: siglongjmp, sigsetjmp.
- Included dependencies named in the file: "test-setjmp.h", <stddef.h>, "analyzer-decls.h".

## Control Flow
The control-flow anchors are inner, outer. The body stays compact and bug-oriented, with just enough branching and calls to reproduce the analyzer behavior tied to the PR or feature name. Relevant call edges include siglongjmp, sigsetjmp.

## Dependencies
Direct textual dependencies are "test-setjmp.h", <stddef.h>, "analyzer-decls.h". It depends on the local `test-setjmp.h` shim to abstract `setjmp`-family macros across targets and test modes. It hooks into analyzer support declarations such as dump helpers and synthetic test intrinsics. Runtime-facing dependencies surfaced by calls include siglongjmp, sigsetjmp. Build-time dependencies are encoded by directives such as dg-require-effective-target: sigsetjmp, dg-warning: 'siglongjmp' called after enclosing function of 'sigsetjmp' has returned, dg-message: 'sigsetjmp' called here.

## Integration Points
`sigsetjmp-5.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-require-effective-target: sigsetjmp, dg-warning: 'siglongjmp' called after enclosing function of 'sigsetjmp' has returned, dg-message: 'sigsetjmp' called here. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
Target-specific assumptions matter here; backend or ABI changes can alter whether the test remains meaningful on all configured architectures. The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-require-effective-target: sigsetjmp, dg-warning: 'siglongjmp' called after enclosing function of 'sigsetjmp' has returned, dg-message: 'sigsetjmp' called here. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on inner, outer. Observed helper calls that often correspond to the checked behavior include siglongjmp, sigsetjmp.
