# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/taint-divisor-1.c

## Purpose
This file is a GCC analyzer testsuite input for `taint-divisor-1.c` that targets taint propagation and misuse detection. Its primary executable surface is test_1, test_2, test_checked_ne_zero, test_checked_gt_zero, test_checked_lt_zero, test_checked_ge_zero, and 2 more. DejaGnu directives constrain the scenario through dg-warning: use of attacker-controlled value 's\\.b' as divisor without checking for zero, dg-bogus: divisor.

## Important APIs/Data Structures
- Function definitions under test: test_1, test_2, test_checked_ne_zero, test_checked_gt_zero, test_checked_lt_zero, test_checked_ge_zero, and 2 more.
- Struct types: st1.
- Included dependencies named in the file: "analyzer-decls.h", <stdio.h>.

## Control Flow
The control-flow anchors are test_1, test_2, test_checked_ne_zero, test_checked_gt_zero, test_checked_lt_zero, test_checked_ge_zero, and 2 more. Branching syntax present in the source includes if=8, else=6, for=6, return=14. The flow moves symbolic untrusted values from acquisition points into guards, indexes, sizes, or sinks where warnings are expected or suppressed.

## Dependencies
Direct textual dependencies are "analyzer-decls.h", <stdio.h>. It hooks into analyzer support declarations such as dump helpers and synthetic test intrinsics. Build-time dependencies are encoded by directives such as dg-warning: use of attacker-controlled value 's\\.b' as divisor without checking for zero, dg-bogus: divisor.

## Integration Points
`taint-divisor-1.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-warning: use of attacker-controlled value 's\\.b' as divisor without checking for zero, dg-bogus: divisor. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-warning: use of attacker-controlled value 's\\.b' as divisor without checking for zero, dg-bogus: divisor. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on test_1, test_2, test_checked_ne_zero, test_checked_gt_zero, test_checked_lt_zero, test_checked_ge_zero, and 2 more.
