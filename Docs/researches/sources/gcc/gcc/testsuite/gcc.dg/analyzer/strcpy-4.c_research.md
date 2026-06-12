# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/strcpy-4.c

## Purpose
This file is a GCC analyzer testsuite input for `strcpy-4.c` that targets string built-in modeling. Its primary executable surface is test_fixed_size_stack_1. DejaGnu directives constrain the scenario through dg-additional-options: -Wno-stringop-overflow, dg-warning: stack-based buffer overflow, heap-based buffer overflow, TRUE.

## Important APIs/Data Structures
- Function definitions under test: test_fixed_size_stack_1.
- Builtins exercised directly: __builtin_malloc.
- Library or harness calls referenced in the test body: strcpy, strlen.
- Included dependencies named in the file: <string.h>, "analyzer-decls.h".

## Control Flow
The control-flow anchors are test_fixed_size_stack_1. Branching syntax present in the source includes if=4, return=8. The body stays compact and bug-oriented, with just enough branching and calls to reproduce the analyzer behavior tied to the PR or feature name. Relevant call edges include strcpy, strlen.

## Dependencies
Direct textual dependencies are <string.h>, "analyzer-decls.h". It hooks into analyzer support declarations such as dump helpers and synthetic test intrinsics. Runtime-facing dependencies surfaced by calls include strcpy, strlen. Build-time dependencies are encoded by directives such as dg-additional-options: -Wno-stringop-overflow, dg-warning: stack-based buffer overflow, heap-based buffer overflow, TRUE.

## Integration Points
`strcpy-4.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-additional-options: -Wno-stringop-overflow, dg-warning: stack-based buffer overflow, heap-based buffer overflow, TRUE. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-additional-options: -Wno-stringop-overflow, dg-warning: stack-based buffer overflow, heap-based buffer overflow, TRUE. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on test_fixed_size_stack_1. Observed helper calls that often correspond to the checked behavior include strcpy, strlen.
