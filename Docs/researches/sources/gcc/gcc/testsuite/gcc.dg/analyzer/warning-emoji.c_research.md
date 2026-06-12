# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/warning-emoji.c

## Purpose
Verify that the final event in an analyzer path gets a "warning" emoji when -fdiagnostics-text-art-charset=emoji (and -fdiagnostics-path-format=inline-events). It primarily checks analyzer diagnostics or symbolic-state handling on a small, targeted C fragment. The scenario is driven mainly through `test`.

## Important APIs/Data Structures
Functions under test: void test(void *p).

## Control Flow
Defines 1 function(s): test. Notable operations in the exercised path: free.

## Dependencies
Compiler-specific dependencies: GCC builtins.

## Integration Points
Expected diagnostics are embedded inline through DejaGnu markers: dg-warning. Integration is with the analyzer regression suite, so state transitions such as allocation, frees, unknown calls, and taint matter more than final machine code.

## Risks
Memory-lifetime modeling is central here, so analyzer or sanitizer changes can easily flip the expected result. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-additional-options "-fdiagnostics-show-line-numbers" } */ | /* { dg-additional-options "-fdiagnostics-show-caret" } */ | /* { dg-additional-options "-fdiagnostics-path-format=inline-events" } */ | /* { dg-additional-options "-fdiagnostics-text-art-charset=emoji" } */ | /* { dg-enable-nn-line-numbers "" } */ | /* { dg-begin-multiline-output "" }. Signal summary: warnings=1, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=4, skip-rules=0.
