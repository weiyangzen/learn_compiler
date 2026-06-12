# Research: sources/gcc/gcc/testsuite/gcc.dg/attr-alias-3.c

## Purpose
This link regression test checks that unit-at-a-time compilation still emits static variables and functions that are only referenced indirectly through aliases. It addresses PR 24295 in the middle end's call-graph and variable-emission logic.

## Important APIs/Data Structures
- `Static variables/functions `lv1`..`lv4` and `lf1`..`lf4` plus alias declarations `Av*a` and `Af*a`.`
- `Some alias references are only kept alive through pointer variables or `__attribute__((used))`.`
- `A final inline `asm volatile` references the indirect pointers to force emission.`

## Control Flow
The file defines several static objects, creates external aliases to them, then forms pointer references through both direct and alias names. `main` contains an empty asm reference to some of those pointers so the optimizer cannot discard them before the link step.

## Dependencies
Target/runtime gating comes from `dg-require-alias "" `. Important harness options: `dg-options "-O2 -fno-common" `.

## Integration Points
It exercises symbol reachability analysis, alias handling, and emission decisions under optimization and `-fno-common`. The opening source comment frames the testcase as: Use real asm for MIPS, to stop the assembler warning about orphaned high-part relocations..

## Risks
Alias-only reachability is easy for whole-unit optimization to get wrong. A regression here can silently drop required symbols rather than producing a clean diagnostic.

## Test/Build Signals
The primary harness mode is `dg-do link `. The test has conditional expected-failure or skip logic for known target limitations, which is part of its stability contract.
