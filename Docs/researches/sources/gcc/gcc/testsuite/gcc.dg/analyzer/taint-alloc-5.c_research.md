# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/taint-alloc-5.c

## Purpose
This file is a GCC analyzer testsuite input for `taint-alloc-5.c` that targets taint propagation and misuse detection. Its primary executable surface is test_1. DejaGnu directives constrain the scenario through dg-warning: state: 'tainted', use of attacker-controlled value 'f\\.num \\* 16' as allocation size without upper-bounds checking" "warning, dg-message: \\(\[0-9\]+\\) use of attacker-controlled value 'f\\.num \\* 16' as allocation size without upper-bounds checking" "final event with expr" { target *-*-* } .-1. The source comment frames the intent as: malloc with tainted size from a field..

## Important APIs/Data Structures
- Function definitions under test: test_1.
- Declared helper or external entry points: __builtin_malloc.
- Struct types: foo.
- GCC attributes or annotations: tainted_args.
- Builtins exercised directly: __builtin_malloc.
- Included dependencies named in the file: "analyzer-decls.h".

## Control Flow
The control-flow anchors are test_1. Branching syntax present in the source includes return=1. The flow moves symbolic untrusted values from acquisition points into guards, indexes, sizes, or sinks where warnings are expected or suppressed.

## Dependencies
Direct textual dependencies are "analyzer-decls.h". It hooks into analyzer support declarations such as dump helpers and synthetic test intrinsics. Build-time dependencies are encoded by directives such as dg-warning: state: 'tainted', use of attacker-controlled value 'f\\.num \\* 16' as allocation size without upper-bounds checking" "warning, dg-message: \\(\[0-9\]+\\) use of attacker-controlled value 'f\\.num \\* 16' as allocation size without upper-bounds checking" "final event with expr" { target *-*-* } .-1.

## Integration Points
`taint-alloc-5.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-warning: state: 'tainted', use of attacker-controlled value 'f\\.num \\* 16' as allocation size without upper-bounds checking" "warning, dg-message: \\(\[0-9\]+\\) use of attacker-controlled value 'f\\.num \\* 16' as allocation size without upper-bounds checking" "final event with expr" { target *-*-* } .-1. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations.

## Risks
Target-specific assumptions matter here; backend or ABI changes can alter whether the test remains meaningful on all configured architectures. The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics. GCC-specific attributes are part of the trigger surface: tainted_args.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-warning: state: 'tainted', use of attacker-controlled value 'f\\.num \\* 16' as allocation size without upper-bounds checking" "warning, dg-message: \\(\[0-9\]+\\) use of attacker-controlled value 'f\\.num \\* 16' as allocation size without upper-bounds checking" "final event with expr" { target *-*-* } .-1. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on test_1.
