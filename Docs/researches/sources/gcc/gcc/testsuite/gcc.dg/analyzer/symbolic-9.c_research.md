# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/symbolic-9.c

## Purpose
This file is a GCC analyzer testsuite input for `symbolic-9.c` that targets targeted analyzer regression coverage. Its primary executable surface is test_conc_conc_ptr_conc_conc_arr, test_conc_conc_ptr_conc_sym_arr, test_conc_conc_ptr_sym_conc_arr, test_conc_conc_ptr_sym_sym_arr, test_sym_conc_ptr_conc_conc_arr, test_sym_conc_ptr_conc_sym_arr, and 10 more. DejaGnu directives constrain the scenario through dg-warning: HEAP_ALLOCATED_REGION, 42, UNKNOWN, dg-bogus: leak" "PR analyzer/105190" { xfail *-*-* }. The source comment frames the intent as: "ptr" write: fully concrete..

## Important APIs/Data Structures
- Function definitions under test: test_conc_conc_ptr_conc_conc_arr, test_conc_conc_ptr_conc_sym_arr, test_conc_conc_ptr_sym_conc_arr, test_conc_conc_ptr_sym_sym_arr, test_sym_conc_ptr_conc_conc_arr, test_sym_conc_ptr_conc_sym_arr, and 10 more.
- Struct types: st.
- Builtins exercised directly: __builtin_malloc.
- Included dependencies named in the file: "analyzer-decls.h".

## Control Flow
The control-flow anchors are test_conc_conc_ptr_conc_conc_arr, test_conc_conc_ptr_conc_sym_arr, test_conc_conc_ptr_sym_conc_arr, test_conc_conc_ptr_sym_sym_arr, test_sym_conc_ptr_conc_conc_arr, test_sym_conc_ptr_conc_sym_arr, and 10 more. Branching syntax present in the source includes return=8. The body stays compact and bug-oriented, with just enough branching and calls to reproduce the analyzer behavior tied to the PR or feature name.

## Dependencies
Direct textual dependencies are "analyzer-decls.h". It hooks into analyzer support declarations such as dump helpers and synthetic test intrinsics. Build-time dependencies are encoded by directives such as dg-warning: HEAP_ALLOCATED_REGION, 42, UNKNOWN, dg-bogus: leak" "PR analyzer/105190" { xfail *-*-* }.

## Integration Points
`symbolic-9.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-warning: HEAP_ALLOCATED_REGION, 42, UNKNOWN, dg-bogus: leak" "PR analyzer/105190" { xfail *-*-* }. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-warning: HEAP_ALLOCATED_REGION, 42, UNKNOWN, dg-bogus: leak" "PR analyzer/105190" { xfail *-*-* }. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on test_conc_conc_ptr_conc_conc_arr, test_conc_conc_ptr_conc_sym_arr, test_conc_conc_ptr_sym_conc_arr, test_conc_conc_ptr_sym_sym_arr, test_sym_conc_ptr_conc_conc_arr, test_sym_conc_ptr_conc_sym_arr, and 10 more.
