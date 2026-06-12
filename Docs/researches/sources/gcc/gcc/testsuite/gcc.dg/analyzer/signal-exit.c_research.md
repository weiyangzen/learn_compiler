# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/signal-exit.c

## Purpose
This file is a GCC analyzer testsuite input for `signal-exit.c` that targets signal-handler registration and async control-flow modeling. Its primary executable surface is handler, main. DejaGnu directives constrain the scenario through dg-require-effective-target: signal, dg-warning: call to 'exit' from within signal handler" "warning, dg-message: note: '_exit' is a possible signal-safe alternative for 'exit'" "replacement note" { target *-*-* } .-1, registering 'handler' as signal handler. The source comment frames the intent as: Example of a bad call within a signal handler with replacement alternative. 'handler' calls 'exit', and 'exit' is not allowed from a signal handler. But '_exit' is allowed..

## Important APIs/Data Structures
- Function definitions under test: handler, main.
- Declared helper or external entry points: body_of_program.
- Library or harness calls referenced in the test body: exit, signal.
- Included dependencies named in the file: <signal.h>, <stdlib.h>.

## Control Flow
The control-flow anchors are handler, main. Branching syntax present in the source includes for=1, return=1. The core flow deliberately crosses ordinary call/return edges so the analyzer has to model rewinds, handler effects, or exceptional resumption precisely. Relevant call edges include exit, signal.

## Dependencies
Direct textual dependencies are <signal.h>, <stdlib.h>. Runtime-facing dependencies surfaced by calls include exit, signal. Build-time dependencies are encoded by directives such as dg-require-effective-target: signal, dg-warning: call to 'exit' from within signal handler" "warning, dg-message: note: '_exit' is a possible signal-safe alternative for 'exit'" "replacement note" { target *-*-* } .-1, registering 'handler' as signal handler.

## Integration Points
`signal-exit.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-require-effective-target: signal, dg-warning: call to 'exit' from within signal handler" "warning, dg-message: note: '_exit' is a possible signal-safe alternative for 'exit'" "replacement note" { target *-*-* } .-1, registering 'handler' as signal handler. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
Target-specific assumptions matter here; backend or ABI changes can alter whether the test remains meaningful on all configured architectures. The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-require-effective-target: signal, dg-warning: call to 'exit' from within signal handler" "warning, dg-message: note: '_exit' is a possible signal-safe alternative for 'exit'" "replacement note" { target *-*-* } .-1, registering 'handler' as signal handler. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on handler, main. Observed helper calls that often correspond to the checked behavior include exit, signal.
