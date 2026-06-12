# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/call-summaries-pr114473.c

## Purpose
This file is a GCC analyzer testsuite input focused on interprocedural call-summary generation and reuse across helper functions and side effects. It encodes the scenario through `baz`, `bar`, `foo`. The file is mainly a compile/analyze regression probe rather than a warning-heavy negative test.

## Important APIs/Data Structures
Defined functions: `baz`, `bar`, `foo`.

## Control Flow
The scenario is split across 3 defined functions, led by `baz`, `bar`, `foo`. Control flow uses 1 `for` construct, 2 `while` constructs to force distinct analyzer states.

## Dependencies
Build behavior depends on explicit options: `"-fanalyzer-call-summaries"`.

## Integration Points
The test integrates directly with the GCC testsuite harness through inline expectation comments rather than runtime assertions.

## Risks
The main risk is a subtle analyzer behavior change that alters path feasibility or symbolic values without producing a normal compile failure.

## Test/Build Signals
dg-additional-options: `"-fanalyzer-call-summaries"`.
