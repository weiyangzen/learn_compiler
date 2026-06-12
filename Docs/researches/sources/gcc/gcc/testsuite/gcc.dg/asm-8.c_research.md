# Research: sources/gcc/gcc/testsuite/gcc.dg/asm-8.c

## Purpose
PR inline-asm/11676. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `foo`.

## Important APIs/Data Structures
Functions under test: void foo(void).

## Control Flow
Defines 1 function(s): foo. Notable operations in the exercised path: inline asm.

## Dependencies
Compiler-specific dependencies: GNU inline assembly syntax.

## Integration Points
Harness mode: compile. Expected diagnostics are embedded inline through DejaGnu markers: dg-bogus. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Inline-assembly diagnostics and register constraints are brittle across parser or target hook changes. The harness often matches exact diagnostics, so wording or reporting-location changes can produce false negatives even when semantics stay correct.

## Test/Build Signals
Relevant directives/comments: /* PR inline-asm/11676 */ | /* { dg-do compile } */ | /* { dg-options "-O -Wall" } */. Signal summary: warnings=0, errors=0, bogus-checks=1, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
