# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-20.c

## Purpose
This test exercises GCC tree-SSA loop canonicalization and unrolling behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. It is explicitly tied to PR tree-optimization/29516. The expected proof point is the presence or absence of tree-dump-times: \\* \[0-9\]*B; (0x) in ivopts in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: gfc_conv_array_transpose(gfc_se * se). Declared helpers or externals: a(int, int, int), b(int, int), c(int, int). Global state under optimization pressure: gfc_rank_cst[7 + 1]. User-defined aggregates: struct gfc_se, struct gfc_ss_info.

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 1 loop construct(s), 0 explicit conditional(s), 0 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O -ftree-vrp -fPIC -fdump-tree-ivopts. External or forward-declared call surfaces include a(int, int, int), b(int, int), c(int, int).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from ivopts. Primary harness assertions include tree-dump-times: \\* \[0-9\]*B; (0x) in ivopts. Embedded comments narrow the expected optimizer contract, for example: PR tree-optimization/29516.

## Risks
The main risk is textual brittleness: small internal representation changes can invalidate dump-pattern assertions even if generated code is still correct. Developer notes also signal fragility around Ivopts should not produce multiplication by a pointer constant..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O -ftree-vrp -fPIC -fdump-tree-ivopts. Verification signals: tree-dump-times: \\* \[0-9\]*B; (0x) in ivopts.
