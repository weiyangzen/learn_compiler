# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/modref-6.c

## Purpose
This test exercises GCC tree-SSA mod/ref alias analysis behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump: parm 0 flags: no_direct_clobber no_indirect_clobber no_direct_escape no_indirect_escape not_returned_directly not_returned_indirectly no_indirect_read in modref1 in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: __attribute__((noinline)) int *test (int *b), __attribute__((noinline, pure)) int *pure_test (int *b), __attribute__((noinline, const)) int *const_test (int *b), test2(). Declared helpers or externals: escape(int *). Global state under optimization pressure: c.

## Control Flow
The file defines 4 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 4 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdump-tree-modref1 -fdump-tree-optimized. External or forward-declared call surfaces include escape(int *).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from modref1, optimized. Primary harness assertions include tree-dump: parm 0 flags: no_direct_clobber no_indirect_clobber no_direct_escape no_indirect_escape not_returned_directly not_returned_indirectly no_indirect_read in modref1; tree-dump: parm 0 flags: not_returned_directly not_returned_indirectly no_indirect_read in modref1. Embedded comments narrow the expected optimizer contract, for example: Flags for normal call..

## Risks
Volatile accesses or noinline attributes are used to pin side effects and can make the test sensitive to inter-pass scheduling changes. Developer notes also signal fragility around Overall we want to make "int a" non escaping..

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdump-tree-modref1 -fdump-tree-optimized. Verification signals: tree-dump: parm 0 flags: no_direct_clobber no_indirect_clobber no_direct_escape no_indirect_escape not_returned_directly not_returned_indirectly no_indirect_read in modref1; tree-dump: parm 0 flags: not_returned_directly not_returned_indirectly no_indirect_read in modref1; tree-dump: parm 0 flags: not_returned_directly in modref1; tree-dump: return 42 in optimized.
