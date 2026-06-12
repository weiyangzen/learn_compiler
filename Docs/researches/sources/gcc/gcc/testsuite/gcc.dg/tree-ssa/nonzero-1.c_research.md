# Research: sources/gcc/gcc/testsuite/gcc.dg/tree-ssa/nonzero-1.c

## Purpose
This test exercises GCC tree-SSA negation and nonzero canonicalization behavior in a small compile-time harness. The source is deliberately compact so the optimizer can expose a single transformation or regression boundary without unrelated noise. The expected proof point is the presence or absence of tree-dump: &a != 0 in optimized in the generated dumps or assembly.

## Important APIs/Data Structures
Defined functions: t(). Declared helpers or externals: __attribute__((weak)). Global state under optimization pressure: a.

## Control Flow
The file defines 1 concrete function body or bodies that are simple enough for GCC to canonicalize early. Control flow uses 0 loop construct(s), 0 explicit conditional(s), 1 return site(s), 0 goto edge(s), and 0 switch statement(s).

## Dependencies
Optimization/test flags are driven by -O2 -fdelete-null-pointer-checks -fdump-tree-optimized. Target gating comes from /* { dg-skip-if "" keeps_null_pointer_checks } */. External or forward-declared call surfaces include __attribute__((weak)).

## Integration Points
The integration point is the GCC testsuite harness: DejaGnu compiles or runs the file, collects pass dumps, and matches the expected textual markers. This case specifically inspects pass artifacts from optimized. Primary harness assertions include tree-dump: &a != 0 in optimized.

## Risks
Target-specific skipping indicates architecture or ABI variance can change dump text or symbol accounting.

## Test/Build Signals
Build mode: compile. Compiler configuration: -O2 -fdelete-null-pointer-checks -fdump-tree-optimized. Verification signals: tree-dump: &a != 0 in optimized.
