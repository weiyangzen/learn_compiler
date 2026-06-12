# Research: sources/gcc/gcc/testsuite/gcc.target/xtensa/shifts.c

## Purpose
Exercises byte-granular shift counts so the backend uses `ssa8l` and `ssa8b` forms instead of generic shift-immediate sequences.

## Important APIs/Data Structures
Notable entry points are `lshift1`, `lshift2`, `lshift3`, `rshift1`, `rshift2`.

## Control Flow
The functions are intentionally straight-line or nearly straight-line so the assembly pattern under test is not obscured by unrelated control-flow decisions.

## Dependencies
The file depends on Xtensa-specific options in `/* { dg-options "-O1" } */` plus any target ABI macros, builtins, or external helper symbols named in the body.

## Integration Points
It integrates with Xtensa instruction selection, ABI lowering, and occasionally RTL expansion. The small function bodies are structured so a single missed combine or ABI decision will show up immediately.

## Risks
Most checks are exact assembler or RTL scans, so harmless scheduling, renamed pseudos, or alternative but equivalent instruction sequences can still trip the test. ABI tests are also sensitive to option defaults and target multilib selection.

## Test/Build Signals
Test success is compile-time only and comes from directives such as /* { dg-final { scan-assembler-not "slli" } } */; /* { dg-final { scan-assembler-times "ssa8l" 2 } } */; /* { dg-final { scan-assembler-times "ssa8b" 2 } } */.
