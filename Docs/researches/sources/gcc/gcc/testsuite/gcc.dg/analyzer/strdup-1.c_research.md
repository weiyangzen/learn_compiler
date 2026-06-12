# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/strdup-1.c

## Purpose
This file is a GCC analyzer testsuite input for `strdup-1.c` that targets string built-in modeling. Its primary executable surface is test_1, test_2, test_3, test_4, test_5, test_6. DejaGnu directives constrain the scenario through dg-warning: leak of 'p', use of possibly-NULL 'p', stack-based buffer over-read, use of uninitialized value 'buf\\\[0\\\]', TRUE, UNKNOWN, dg-message: allocated here, this call could return NULL, while looking for null terminator for argument 1 \\('&buf'\\) of 'strdup'..." "event" { target *-*-* } .-1.

## Important APIs/Data Structures
- Function definitions under test: test_1, test_2, test_3, test_4, test_5, test_6.
- Declared helper or external entry points: requires_nonnull, strdup.
- GCC attributes or annotations: nonnull.
- Builtins exercised directly: __builtin_strdup.
- Library or harness calls referenced in the test body: free, strdup.
- Included dependencies named in the file: <string.h>, <stdlib.h>, "analyzer-decls.h".

## Control Flow
The control-flow anchors are test_1, test_2, test_3, test_4, test_5, test_6. Branching syntax present in the source includes if=2, for=5, while=2, return=8. The body stays compact and bug-oriented, with just enough branching and calls to reproduce the analyzer behavior tied to the PR or feature name. Relevant call edges include free, strdup.

## Dependencies
Direct textual dependencies are <string.h>, <stdlib.h>, "analyzer-decls.h". It hooks into analyzer support declarations such as dump helpers and synthetic test intrinsics. Runtime-facing dependencies surfaced by calls include free, strdup. Build-time dependencies are encoded by directives such as dg-warning: leak of 'p', use of possibly-NULL 'p', stack-based buffer over-read, use of uninitialized value 'buf\\\[0\\\]', TRUE, UNKNOWN, dg-message: allocated here, this call could return NULL, while looking for null terminator for argument 1 \\('&buf'\\) of 'strdup'..." "event" { target *-*-* } .-1.

## Integration Points
`strdup-1.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-warning: leak of 'p', use of possibly-NULL 'p', stack-based buffer over-read, use of uninitialized value 'buf\\\[0\\\]', TRUE, UNKNOWN, dg-message: allocated here, this call could return NULL, while looking for null terminator for argument 1 \\('&buf'\\) of 'strdup'..." "event" { target *-*-* } .-1. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
Target-specific assumptions matter here; backend or ABI changes can alter whether the test remains meaningful on all configured architectures. The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics. GCC-specific attributes are part of the trigger surface: nonnull.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-warning: leak of 'p', use of possibly-NULL 'p', stack-based buffer over-read, use of uninitialized value 'buf\\\[0\\\]', TRUE, UNKNOWN, dg-message: allocated here, this call could return NULL, while looking for null terminator for argument 1 \\('&buf'\\) of 'strdup'..." "event" { target *-*-* } .-1. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on test_1, test_2, test_3, test_4, test_5, test_6. Observed helper calls that often correspond to the checked behavior include free, strdup.
