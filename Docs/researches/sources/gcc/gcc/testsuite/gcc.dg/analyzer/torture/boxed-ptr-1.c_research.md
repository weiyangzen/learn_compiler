# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/torture/boxed-ptr-1.c

## Purpose
This file is a GCC analyzer testsuite input for `boxed-ptr-1.c` that targets stress coverage for unusual IR and target-specific constructs. Its primary executable surface is boxed_malloc, boxed_free, test_1, test_2, test_3. DejaGnu directives constrain the scenario through dg-require-effective-target: size24plus, dg-skip-if: { *-*-* } { "-fno-fat-lto-objects" } { "" }, dg-warning: dereference of possibly-NULL '\[^\n\r\]*', 2 processed enodes, 1 processed enode, 4 processed enodes, dg-message: following 'false' branch.

## Important APIs/Data Structures
- Function definitions under test: boxed_malloc, boxed_free, test_1, test_2, test_3.
- Struct types: boxed_ptr.
- File-scope state: boxed_null.
- GCC attributes or annotations: noinline.
- Library or harness calls referenced in the test body: free, malloc.
- Included dependencies named in the file: <stdlib.h>, "../analyzer-decls.h".

## Control Flow
The control-flow anchors are boxed_malloc, boxed_free, test_1, test_2, test_3. Branching syntax present in the source includes if=4, else=1, switch=1, case=3, return=3. The code intentionally compresses unusual arithmetic, aliasing, or inline assembly patterns into a small harness so analyzer path exploration stays on the historical bug trigger. Relevant call edges include free, malloc.

## Dependencies
Direct textual dependencies are <stdlib.h>, "../analyzer-decls.h". It hooks into analyzer support declarations such as dump helpers and synthetic test intrinsics. Runtime-facing dependencies surfaced by calls include free, malloc. Build-time dependencies are encoded by directives such as dg-require-effective-target: size24plus, dg-skip-if: { *-*-* } { "-fno-fat-lto-objects" } { "" }, dg-warning: dereference of possibly-NULL '\[^\n\r\]*', 2 processed enodes, 1 processed enode, 4 processed enodes, dg-message: following 'false' branch.

## Integration Points
`boxed-ptr-1.c` integrates with the GCC DejaGnu harness as a single focused regression case. Its observable contract is communicated through dg-require-effective-target: size24plus, dg-skip-if: { *-*-* } { "-fno-fat-lto-objects" } { "" }, dg-warning: dereference of possibly-NULL '\[^\n\r\]*', 2 processed enodes, 1 processed enode, 4 processed enodes, dg-message: following 'false' branch. The main integration point is diagnostic matching: emitted warnings, notes, or path dumps must line up with the inline expectations. Within the torture subset it also stress-tests analyzer robustness against code shapes borrowed from real kernels, compilers, or minimized bug reproducers.

## Risks
Target-specific assumptions matter here; backend or ABI changes can alter whether the test remains meaningful on all configured architectures. The expectations are wording- and location-sensitive, so diagnostic formatting refactors can fail the test without changing analyzer semantics. GCC-specific attributes are part of the trigger surface: noinline. The reduced reproducer may depend on undefined, implementation-defined, or optimization-shaped behavior that is stable enough for regression testing but fragile to cleanup.

## Test/Build Signals
Inline harness directives supply the primary build/run signals: dg-require-effective-target: size24plus, dg-skip-if: { *-*-* } { "-fno-fat-lto-objects" } { "" }, dg-warning: dereference of possibly-NULL '\[^\n\r\]*', 2 processed enodes, 1 processed enode, 4 processed enodes, dg-message: following 'false' branch. Diagnostic text and path placement are part of the pass/fail condition. Function-level triggers for the harness are centered on boxed_malloc, boxed_free, test_1, test_2, test_3. Observed helper calls that often correspond to the checked behavior include free, malloc.
