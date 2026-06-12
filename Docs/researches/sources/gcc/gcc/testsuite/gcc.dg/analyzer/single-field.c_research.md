# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/single-field.c

## Purpose
This file is a GCC analyzer testsuite input for `single-field.c` that targets targeted analyzer regression coverage. Its primary executable surface is test_1, __analyzer_called_by_test_2, test_2, __analyzer_called_by_test_3, test_3. DejaGnu directives constrain the scenario through dg-warning: svalue: 'INIT_VAL\\(f.ptr\\)', double-'free' of 'f_outer.ptr', double-'free' of 'n_outer.f.ptr'.

## Important APIs/Data Structures
- Function definitions under test: test_1, __analyzer_called_by_test_2, test_2, __analyzer_called_by_test_3, test_3.
- Struct types: foo, nested.
- Library or harness calls referenced in the test body: free.
- Included dependencies named in the file: <stdlib.h>, "analyzer-decls.h".

## Control Flow
The control-flow anchors are test_1, __analyzer_called_by_test_2, test_2, __analyzer_called_by_test_3, test_3. The body stays compact and bug-oriented, with just enough branching and calls to reproduce the analyzer behavior tied to the PR or feature name. Relevant call edges include free.

## Dependencies
Direct textual dependencies are <stdlib.h>, "analyzer-decls.h". It hooks into analyzer support declarations such as dump helpers and synthetic test intrinsics. Runtime-facing dependencies surfaced by calls include free. Build-time dependencies are encoded by directives such as dg-warning: svalue: 'INIT_VAL\\(f.ptr\\)', double-'free' of 'f_outer.ptr', double-'free' of 'n_outer.f.ptr'.

## Integration Points
`single-field.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-warning: svalue: 'INIT_VAL\\(f.ptr\\)', double-'free' of 'f_outer.ptr', double-'free' of 'n_outer.f.ptr'. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-warning: svalue: 'INIT_VAL\\(f.ptr\\)', double-'free' of 'f_outer.ptr', double-'free' of 'n_outer.f.ptr'. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on test_1, __analyzer_called_by_test_2, test_2, __analyzer_called_by_test_3, test_3. Observed helper calls that often correspond to the checked behavior include free.
