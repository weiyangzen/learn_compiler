# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/taint-size-access-attr-1.c

## Purpose
This file is a GCC analyzer testsuite input for `taint-size-access-attr-1.c` that targets taint propagation and misuse detection. Its primary executable surface is test_fn_read_only, test_fn_sanitized, test_fn_no_size. DejaGnu directives constrain the scenario through dg-additional-options: -fanalyzer-show-duplicate-count, dg-warning: state: 'tainted', use of attacker-controlled value 'tmp.sz' as size without upper-bounds checking" "warning, state: 'has_ub', dg-message: parameter 2 of 'extern_fn_read_only' marked as a size via attribute 'access \\(read_only, 1, 2\\)', \\(\[0-9\]+\\) 'tmp' gets an unchecked value here" "event: tmp gets unchecked value" { xfail *-*-* }, \\(\[0-9\]+\\) following 'true' branch\\.\\.\\." "event: following true branch" { target *-*-* } .-1, \\(\[0-9\]+\\) \\.\\.\\.to here" "event: to here" { target *-*-* } .-1, dg-bogus: duplicate" "duplicate" { target *-*-* } .-1, use of attacker-controlled value. The source comment frames the intent as: Passing tainted sizes to external functions with attribute ((access)) with a size-index..

## Important APIs/Data Structures
- Function definitions under test: test_fn_read_only, test_fn_sanitized, test_fn_no_size.
- Declared helper or external entry points: extern_fn_no_size.
- Struct types: foo.
- File-scope state: buf.
- GCC attributes or annotations: access (read_only, 1, 2, access (read_only, 1.
- Included dependencies named in the file: "analyzer-decls.h", <stdio.h>, <stdlib.h>, <string.h>.

## Control Flow
The control-flow anchors are test_fn_read_only, test_fn_sanitized, test_fn_no_size. Branching syntax present in the source includes if=6, return=1. The flow moves symbolic untrusted values from acquisition points into guards, indexes, sizes, or sinks where warnings are expected or suppressed.

## Dependencies
Direct textual dependencies are "analyzer-decls.h", <stdio.h>, <stdlib.h>, <string.h>. It hooks into analyzer support declarations such as dump helpers and synthetic test intrinsics. Build-time dependencies are encoded by directives such as dg-additional-options: -fanalyzer-show-duplicate-count, dg-warning: state: 'tainted', use of attacker-controlled value 'tmp.sz' as size without upper-bounds checking" "warning, state: 'has_ub', dg-message: parameter 2 of 'extern_fn_read_only' marked as a size via attribute 'access \\(read_only, 1, 2\\)', \\(\[0-9\]+\\) 'tmp' gets an unchecked value here" "event: tmp gets unchecked value" { xfail *-*-* }, \\(\[0-9\]+\\) following 'true' branch\\.\\.\\." "event: following true branch" { target *-*-* } .-1, \\(\[0-9\]+\\) \\.\\.\\.to here" "event: to here" { target *-*-* } .-1, dg-bogus: duplicate" "duplicate" { target *-*-* } .-1, use of attacker-controlled value.

## Integration Points
`taint-size-access-attr-1.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-additional-options: -fanalyzer-show-duplicate-count, dg-warning: state: 'tainted', use of attacker-controlled value 'tmp.sz' as size without upper-bounds checking" "warning, state: 'has_ub', dg-message: parameter 2 of 'extern_fn_read_only' marked as a size via attribute 'access \\(read_only, 1, 2\\)', \\(\[0-9\]+\\) 'tmp' gets an unchecked value here" "event: tmp gets unchecked value" { xfail *-*-* }, \\(\[0-9\]+\\) following 'true' branch\\.\\.\\." "event: following true branch" { target *-*-* } .-1, \\(\[0-9\]+\\) \\.\\.\\.to here" "event: to here" { target *-*-* } .-1, dg-bogus: duplicate" "duplicate" { target *-*-* } .-1, use of attacker-controlled value. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
Target-specific assumptions matter here; backend or ABI changes can alter whether the test remains meaningful on all configured architectures. The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics. GCC-specific attributes are part of the trigger surface: access (read_only, 1, 2, access (read_only, 1.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-additional-options: -fanalyzer-show-duplicate-count, dg-warning: state: 'tainted', use of attacker-controlled value 'tmp.sz' as size without upper-bounds checking" "warning, state: 'has_ub', dg-message: parameter 2 of 'extern_fn_read_only' marked as a size via attribute 'access \\(read_only, 1, 2\\)', \\(\[0-9\]+\\) 'tmp' gets an unchecked value here" "event: tmp gets unchecked value" { xfail *-*-* }, \\(\[0-9\]+\\) following 'true' branch\\.\\.\\." "event: following true branch" { target *-*-* } .-1, \\(\[0-9\]+\\) \\.\\.\\.to here" "event: to here" { target *-*-* } .-1, dg-bogus: duplicate" "duplicate" { target *-*-* } .-1, use of attacker-controlled value. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on test_fn_read_only, test_fn_sanitized, test_fn_no_size.
