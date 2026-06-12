# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/use-after-free.c

## Purpose
This file is a GCC static analyzer testsuite case named `use-after-free`. It primarily checks analyzer diagnostics or symbolic-state handling on a small, targeted C fragment. The scenario is driven mainly through `free_a_list_badly`.

## Important APIs/Data Structures
Functions under test: void free_a_list_badly(struct link *n). Named structs/unions/enums referenced: struct link.

## Control Flow
Defines 1 function(s): free_a_list_badly. Observable branching/iteration constructs: while x1. Notable operations in the exercised path: free.

## Dependencies
Headers included: <stdlib.h>, "analyzer-decls.h".

## Integration Points
Expected diagnostics are embedded inline through DejaGnu markers: dg-warning, dg-message. Integration is with the analyzer regression suite, so state transitions such as allocation, frees, unknown calls, and taint matter more than final machine code.

## Risks
Memory-lifetime modeling is central here, so analyzer or sanitizer changes can easily flip the expected result. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* { dg-additional-options "-Wno-analyzer-too-complex -Wno-analyzer-symbol-too-complex" } */. Signal summary: warnings=1, errors=0, bogus-checks=0, messages=1, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
