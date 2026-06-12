# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/sensitive-1.c

## Purpose
This file is a GCC analyzer testsuite input for `sensitive-1.c` that targets targeted analyzer regression coverage. Its primary executable surface is test_1, test_2, test_3, test_4, called_by_test_5, test_5, and 1 more. DejaGnu directives constrain the scenario through dg-additional-options: -std=gnu17, dg-warning: sensitive value 'password' written to output file \\\[CWE-532\\\]" "warning, sensitive value 'password' written to output file \\\[CWE-532\\\], sensitive value 'value' written to output file \\\[CWE-532\\\], dg-message: \\(1\\) sensitive value acquired here, \\(2\\) sensitive value 'password' written to output file; acquired at \\(1\\)" "event" { target *-*-* } .-1, passing sensitive value 'password' in call to 'called_by_test_5' from 'test_5', sensitive value acquired here, returning sensitive value to 'test_6' from 'called_by_test_6'. The source comment frames the intent as: Solaris needs this for <unistd.h> to declare getpass..

## Important APIs/Data Structures
- Function definitions under test: test_1, test_2, test_3, test_4, called_by_test_5, test_5, and 1 more.
- Declared helper or external entry points: getpass.
- Preprocessor fixtures: __EXTENSIONS__.
- Library or harness calls referenced in the test body: fprintf, printf, strlen.
- Included dependencies named in the file: <stdio.h>, <unistd.h>, <string.h>.

## Control Flow
The control-flow anchors are test_1, test_2, test_3, test_4, called_by_test_5, test_5, and 1 more. Branching syntax present in the source includes for=1, case=2, return=1. The body stays compact and bug-oriented, with just enough branching and calls to reproduce the analyzer behavior tied to the PR or feature name. Relevant call edges include fprintf, printf, strlen.

## Dependencies
Direct textual dependencies are <stdio.h>, <unistd.h>, <string.h>. Runtime-facing dependencies surfaced by calls include fprintf, printf, strlen. Build-time dependencies are encoded by directives such as dg-additional-options: -std=gnu17, dg-warning: sensitive value 'password' written to output file \\\[CWE-532\\\]" "warning, sensitive value 'password' written to output file \\\[CWE-532\\\], sensitive value 'value' written to output file \\\[CWE-532\\\], dg-message: \\(1\\) sensitive value acquired here, \\(2\\) sensitive value 'password' written to output file; acquired at \\(1\\)" "event" { target *-*-* } .-1, passing sensitive value 'password' in call to 'called_by_test_5' from 'test_5', sensitive value acquired here, returning sensitive value to 'test_6' from 'called_by_test_6'.

## Integration Points
`sensitive-1.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-additional-options: -std=gnu17, dg-warning: sensitive value 'password' written to output file \\\[CWE-532\\\]" "warning, sensitive value 'password' written to output file \\\[CWE-532\\\], sensitive value 'value' written to output file \\\[CWE-532\\\], dg-message: \\(1\\) sensitive value acquired here, \\(2\\) sensitive value 'password' written to output file; acquired at \\(1\\)" "event" { target *-*-* } .-1, passing sensitive value 'password' in call to 'called_by_test_5' from 'test_5', sensitive value acquired here, returning sensitive value to 'test_6' from 'called_by_test_6'. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
Target-specific assumptions matter here; backend or ABI changes can alter whether the test remains meaningful on all configured architectures. The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-additional-options: -std=gnu17, dg-warning: sensitive value 'password' written to output file \\\[CWE-532\\\]" "warning, sensitive value 'password' written to output file \\\[CWE-532\\\], sensitive value 'value' written to output file \\\[CWE-532\\\], dg-message: \\(1\\) sensitive value acquired here, \\(2\\) sensitive value 'password' written to output file; acquired at \\(1\\)" "event" { target *-*-* } .-1, passing sensitive value 'password' in call to 'called_by_test_5' from 'test_5', sensitive value acquired here, returning sensitive value to 'test_6' from 'called_by_test_6'. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on test_1, test_2, test_3, test_4, called_by_test_5, test_5, and 1 more. Observed helper calls that often correspond to the checked behavior include fprintf, printf, strlen.
