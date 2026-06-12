# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/strcpy-3.c

## Purpose
This file is a GCC analyzer testsuite input for `strcpy-3.c` that targets string built-in modeling. Its primary executable surface is test_1, test_2. DejaGnu directives constrain the scenario through dg-warning: region_svalue.*?'buf', TRUE.

## Important APIs/Data Structures
- Function definitions under test: test_1, test_2.
- Builtins exercised directly: __builtin_strcpy.
- Library or harness calls referenced in the test body: strcpy, strlen.
- Included dependencies named in the file: <string.h>, "analyzer-decls.h".

## Control Flow
The control-flow anchors are test_1, test_2. The body stays compact and bug-oriented, with just enough branching and calls to reproduce the analyzer behavior tied to the PR or feature name. Relevant call edges include strcpy, strlen.

## Dependencies
Direct textual dependencies are <string.h>, "analyzer-decls.h". It hooks into analyzer support declarations such as dump helpers and synthetic test intrinsics. Runtime-facing dependencies surfaced by calls include strcpy, strlen. Build-time dependencies are encoded by directives such as dg-warning: region_svalue.*?'buf', TRUE.

## Integration Points
`strcpy-3.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-warning: region_svalue.*?'buf', TRUE. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-warning: region_svalue.*?'buf', TRUE. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on test_1, test_2. Observed helper calls that often correspond to the checked behavior include strcpy, strlen.
