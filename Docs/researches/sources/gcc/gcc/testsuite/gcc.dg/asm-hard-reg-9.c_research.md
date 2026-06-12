# Research: sources/gcc/gcc/testsuite/gcc.dg/asm-hard-reg-9.c

## Purpose
Ensure that if the reload register for operand 2 is resued for operand 3, that exclude start hard regs coming from operand 3 are taken into account. Otherwise a different register than r8 may be chosen rendering the insn after LRA unsatisfiable. It primarily checks front-end acceptance, diagnostics, builtin semantics, or generated code in the generic `gcc.dg` harness. The scenario is driven mainly through `test`.

## Important APIs/Data Structures
Functions under test: long test().

## Control Flow
Defines 1 function(s): test. Observable branching/iteration constructs: return x1. Notable operations in the exercised path: inline asm.

## Dependencies
Compiler-specific dependencies: GNU inline assembly syntax.

## Integration Points
Harness mode: compile. Integration is with the generic `gcc.dg` harness, typically covering parser behavior, tree lowering, warning generation, or builtin expansion.

## Risks
Inline-assembly diagnostics and register constraints are brittle across parser or target hook changes.

## Test/Build Signals
Relevant directives/comments: /* { dg-do compile { target { s390*-*-* || { x86_64-*-* && lp64 } } } } */ | /* { dg-options "-O2" } */. Signal summary: warnings=0, errors=0, bogus-checks=0, messages=0, final-scans=0, target-requirements=0, option-blocks=1, skip-rules=0.
