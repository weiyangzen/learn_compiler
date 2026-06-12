# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/signal-5.c

## Purpose
This file is a GCC analyzer testsuite input for `signal-5.c` that targets signal-handler registration and async control-flow modeling. Its primary executable surface is handler, main. DejaGnu directives constrain the scenario through dg-require-effective-target: signal, dg-warning: call to 'malloc' from within signal handler, call to 'free' from within signal handler, dg-message: registering 'handler' as signal handler. The source comment frames the intent as: Example of other bad calls within a signal handler..

## Important APIs/Data Structures
- Function definitions under test: handler, main.
- Declared helper or external entry points: do_stuff, body_of_program.
- Library or harness calls referenced in the test body: free, malloc, signal.
- Included dependencies named in the file: <stdlib.h>, <signal.h>.

## Control Flow
The control-flow anchors are handler, main. Branching syntax present in the source includes return=1. The core flow deliberately crosses ordinary call/return edges so the analyzer has to model rewinds, handler effects, or exceptional resumption precisely. Relevant call edges include free, malloc, signal.

## Dependencies
Direct textual dependencies are <stdlib.h>, <signal.h>. Runtime-facing dependencies surfaced by calls include free, malloc, signal. Build-time dependencies are encoded by directives such as dg-require-effective-target: signal, dg-warning: call to 'malloc' from within signal handler, call to 'free' from within signal handler, dg-message: registering 'handler' as signal handler.

## Integration Points
`signal-5.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-require-effective-target: signal, dg-warning: call to 'malloc' from within signal handler, call to 'free' from within signal handler, dg-message: registering 'handler' as signal handler. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
Target-specific assumptions matter here; backend or ABI changes can alter whether the test remains meaningful on all configured architectures. The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-require-effective-target: signal, dg-warning: call to 'malloc' from within signal handler, call to 'free' from within signal handler, dg-message: registering 'handler' as signal handler. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on handler, main. Observed helper calls that often correspond to the checked behavior include free, malloc, signal.
