# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/taint-alloc-2.c

## Purpose
This file is a GCC analyzer testsuite input for `taint-alloc-2.c` that targets taint propagation and misuse detection. DejaGnu directives constrain the scenario through dg-warning: state: 'tainted', use of attacker-controlled value 'tmp\\.num \\* 16' as allocation size without upper-bounds checking" "warning, dg-message: \\(\[0-9\]+\\) 'tmp' gets an unchecked value here" "event: tmp gets unchecked value" { xfail *-*-* }, \\(\[0-9\]+\\) use of attacker-controlled value 'tmp\\.num \\* 16' as allocation size without upper-bounds checking" "final event with expr" { target *-*-* } .-1. The source comment frames the intent as: malloc with tainted size from a field..

## Important APIs/Data Structures
- Declared helper or external entry points: malloc.
- Struct types: foo.
- Library or harness calls referenced in the test body: malloc.
- Included dependencies named in the file: "analyzer-decls.h", <stdio.h>, <stdlib.h>, <string.h>.

## Control Flow
Branching syntax present in the source includes return=1. The flow moves symbolic untrusted values from acquisition points into guards, indexes, sizes, or sinks where warnings are expected or suppressed. Relevant call edges include malloc.

## Dependencies
Direct textual dependencies are "analyzer-decls.h", <stdio.h>, <stdlib.h>, <string.h>. It hooks into analyzer support declarations such as dump helpers and synthetic test intrinsics. Runtime-facing dependencies surfaced by calls include malloc. Build-time dependencies are encoded by directives such as dg-warning: state: 'tainted', use of attacker-controlled value 'tmp\\.num \\* 16' as allocation size without upper-bounds checking" "warning, dg-message: \\(\[0-9\]+\\) 'tmp' gets an unchecked value here" "event: tmp gets unchecked value" { xfail *-*-* }, \\(\[0-9\]+\\) use of attacker-controlled value 'tmp\\.num \\* 16' as allocation size without upper-bounds checking" "final event with expr" { target *-*-* } .-1.

## Integration Points
`taint-alloc-2.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-warning: state: 'tainted', use of attacker-controlled value 'tmp\\.num \\* 16' as allocation size without upper-bounds checking" "warning, dg-message: \\(\[0-9\]+\\) 'tmp' gets an unchecked value here" "event: tmp gets unchecked value" { xfail *-*-* }, \\(\[0-9\]+\\) use of attacker-controlled value 'tmp\\.num \\* 16' as allocation size without upper-bounds checking" "final event with expr" { target *-*-* } .-1. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
Target-specific assumptions matter here; backend or ABI changes can alter whether the test remains meaningful on all configured architectures. The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-warning: state: 'tainted', use of attacker-controlled value 'tmp\\.num \\* 16' as allocation size without upper-bounds checking" "warning, dg-message: \\(\[0-9\]+\\) 'tmp' gets an unchecked value here" "event: tmp gets unchecked value" { xfail *-*-* }, \\(\[0-9\]+\\) use of attacker-controlled value 'tmp\\.num \\* 16' as allocation size without upper-bounds checking" "final event with expr" { target *-*-* } .-1. Diagnostic text and path placement are part of the pass/fail condition. Observed helper calls that often correspond to the checked behavior include malloc.
