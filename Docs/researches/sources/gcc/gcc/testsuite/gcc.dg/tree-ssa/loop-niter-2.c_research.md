# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/loop-niter-2.c

## Purpose
This test exercises GCC tree-SSA loop iteration analysis behavior in a small run-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump: Replacing uses of: .* with: 3643904208 in sccp in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: b(u8 d, u32 e, u32 g), main(void).

## Control Flow
The file defines 2 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 2 loop construct(s), 1 explicit conditional(s), 2 return site(s), 0 goto edge(s), and 0 switch statement(s). Observable side effects are anchored through calls such as __builtin_abort, g, which prevents the optimizer from deleting the scenario outright.

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-sccp-details.

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from sccp. Because the harness executes the binary, semantic correctness is checked in addition to textual optimization evidence. Primary harness assertions include tree-dump: Replacing uses of: .* with: 3643904208 in sccp. Embedded comments narrow the expected optimizer contract, for example: Niter analyzer should be able to compute niters for the loop even though IV:d wraps..

## Risks
Runtime-checking variants can fail either because of a misoptimization or because the optimizer no longer reaches the intended canonical form. Developer notes also signal fragility around Niter analyzer should be able to compute niters for the loop even though IV:d wraps..

## Test/Build Signals
Build mode: run. Compiler configuration: -O2 -fdump-tree-sccp-details. Verification signals: tree-dump: Replacing uses of: .* with: 3643904208 in sccp.
