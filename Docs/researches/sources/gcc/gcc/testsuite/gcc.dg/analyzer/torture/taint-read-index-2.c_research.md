# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/torture/taint-read-index-2.c

## Purpose
20 is still an out-of-bounds error (off-by-one) but we don't check for that, just that bounds have been imposed. It primarily checks analyzer diagnostics or symbolic-state handling on a small, targeted C fragment. The scenario is decomposed across 4 helper/test functions.

## Important APIs/Data Structures
Functions under test: static int called_by_test_1(int iarg); int __attribute__((tainted_args)) test_1 (unsigned long ularg); static int called_by_test_2(int iarg); static int called_by_test_4(int iarg).

## Control Flow
Defines 4 function(s): called_by_test_1, __attribute__, called_by_test_2, called_by_test_4. Observable branching/iteration constructs: if x3, switch x4, return x29.

## Dependencies
Compiler-specific dependencies: GNU attributes.

## Integration Points
Expected diagnostics are embedded inline through DejaGnu markers: dg-warning, dg-bogus. Integration is with the analyzer regression suite, so state transitions such as allocation, frees, unknown calls, and taint matter more than final machine code.

## Risks
Control-flow reshaping around `switch` statements can alter scope/lifetime semantics and invalidate the intended coverage. Attribute propagation and special-case semantic rules can change independently of surrounding syntax, producing unexpected behavior shifts. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-skip-if "" { *-*-* } { "-fno-fat-lto-objects" } { "" } } */. Signal summary: warnings=4, errors=0, bogus-checks=10, messages=0, final-scans=0, target-requirements=0, option-blocks=0, skip-rules=1.
