# Research: sources/gcc/gcc/testsuite/gcc.dg/sibcall-11.c

## Purpose
Verifies sibling-call and tail-call optimization while also checking that stack-frame reuse remains semantically correct.

## Important APIs/Data Structures
Defined functions: g. Named aggregates struct A. Relevant file-scope state includes struct A { }.

## Control Flow
The file contributes helper logic whose flow is crafted to trigger a specific optimization or code-generation path when another test links or compiles it.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
Tail-call regressions can preserve return values while still breaking stack-frame reuse or call/return conventions.

## Test/Build Signals
dg-do expects `unspecified`. Key options: `-O2`.
