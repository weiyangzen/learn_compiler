# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/torture/poc.c

## Purpose
This file is a GCC analyzer testsuite input for `poc.c` that targets stress coverage for unusual IR and target-specific constructs. Its primary executable surface is test_1, test_2, main. DejaGnu directives constrain the scenario through dg-do: link, dg-warning: double-free.

## Important APIs/Data Structures
- Function definitions under test: test_1, test_2, main.
- Struct types: s.
- Library or harness calls referenced in the test body: free.
- Included dependencies named in the file: <stdlib.h>.

## Control Flow
The control-flow anchors are test_1, test_2, main. The code intentionally compresses unusual arithmetic, aliasing, or inline assembly patterns into a small harness so analyzer path exploration stays on the historical bug trigger. Relevant call edges include free.

## Dependencies
Direct textual dependencies are <stdlib.h>. Runtime-facing dependencies surfaced by calls include free. Build-time dependencies are encoded by directives such as dg-do: link, dg-warning: double-free.

## Integration Points
`poc.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-do: link, dg-warning: double-free. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations. Within the torture subset it also stress-tests analyzer robustness against code shapes borrowed from real kernels, compilers, or minimized bug reproducers.

## Risks
The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics. The reduced reproducer may depend on undefined, implementation-defined, or optimization-shaped behavior that is stable enough for regression testing but fragile to cleanup.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-do: link, dg-warning: double-free. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on test_1, test_2, main. Observed helper calls that often correspond to the checked behavior include free.
