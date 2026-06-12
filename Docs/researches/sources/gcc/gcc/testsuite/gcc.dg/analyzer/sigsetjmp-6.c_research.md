# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/sigsetjmp-6.c

## Purpose
This file is a GCC analyzer testsuite input for `sigsetjmp-6.c` that targets non-local control transfer modeling. Its primary executable surface is inner, outer. DejaGnu directives constrain the scenario through dg-require-effective-target: sigsetjmp, dg-warning: leak of 'ptr'" "warning, dg-message: allocated here, rewinding from 'siglongjmp' in 'inner'" " event: rewind from" { target *-*-* } .-1, 'sigsetjmp' called here" "event: sigsetjmp call, to 'sigsetjmp' in 'outer'" "event: rewind to" { target *-*-* } .-1.

## Important APIs/Data Structures
- Function definitions under test: inner, outer.
- Declared helper or external entry points: foo.
- File-scope state: env.
- GCC attributes or annotations: __pure__.
- Library or harness calls referenced in the test body: foo, free, malloc, siglongjmp, sigsetjmp.
- Included dependencies named in the file: "test-setjmp.h", <stddef.h>, <stdlib.h>.

## Control Flow
The control-flow anchors are inner, outer. Branching syntax present in the source includes if=1. The body stays compact and bug-oriented, with just enough branching and calls to reproduce the analyzer behavior tied to the PR or feature name. Relevant call edges include foo, free, malloc, siglongjmp, sigsetjmp.

## Dependencies
Direct textual dependencies are "test-setjmp.h", <stddef.h>, <stdlib.h>. It depends on the local `test-setjmp.h` shim to abstract `setjmp`-family macros across targets and test modes. Runtime-facing dependencies surfaced by calls include foo, free, malloc, siglongjmp, sigsetjmp. Build-time dependencies are encoded by directives such as dg-require-effective-target: sigsetjmp, dg-warning: leak of 'ptr'" "warning, dg-message: allocated here, rewinding from 'siglongjmp' in 'inner'" " event: rewind from" { target *-*-* } .-1, 'sigsetjmp' called here" "event: sigsetjmp call, to 'sigsetjmp' in 'outer'" "event: rewind to" { target *-*-* } .-1.

## Integration Points
`sigsetjmp-6.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-require-effective-target: sigsetjmp, dg-warning: leak of 'ptr'" "warning, dg-message: allocated here, rewinding from 'siglongjmp' in 'inner'" " event: rewind from" { target *-*-* } .-1, 'sigsetjmp' called here" "event: sigsetjmp call, to 'sigsetjmp' in 'outer'" "event: rewind to" { target *-*-* } .-1. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
Target-specific assumptions matter here; backend or ABI changes can alter whether the test remains meaningful on all configured architectures. The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics. GCC-specific attributes are part of the trigger surface: __pure__.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-require-effective-target: sigsetjmp, dg-warning: leak of 'ptr'" "warning, dg-message: allocated here, rewinding from 'siglongjmp' in 'inner'" " event: rewind from" { target *-*-* } .-1, 'sigsetjmp' called here" "event: sigsetjmp call, to 'sigsetjmp' in 'outer'" "event: rewind to" { target *-*-* } .-1. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on inner, outer. Observed helper calls that often correspond to the checked behavior include foo, free, malloc, siglongjmp, sigsetjmp.
