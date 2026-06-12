# Research: sources/gcc/gcc/testsuite/gcc.target/xtensa/elim_callee_saved.c

## Purpose
Exercises callee-saved register elimination across normal frames, large frames, alloca frames, and an `optimize(0)` corner case.

## Important APIs/Data Structures
Notable entry points are `test0`, `test1`, `test2`, `__attribute__`. The source explicitly exercises builtins such as `__builtin_alloca`. External callees are used to pin down ABI behavior, call boundaries, or side effects that would otherwise be optimized away.

## Control Flow
The helper functions are straight-line code, and `main` supplies a concrete value-based regression check so the test covers correctness as well as code shape.

## Dependencies
The file depends on Xtensa-specific options in `/* { dg-options "-O2 -mabi=call0" } */` plus any target ABI macros, builtins, or external helper symbols named in the body.

## Integration Points
It integrates with Xtensa instruction selection, ABI lowering, and occasionally RTL expansion. The small function bodies are structured so a single missed combine or ABI decision will show up immediately.

## Risks
Most checks are exact assembler or RTL scans, so harmless scheduling, renamed pseudos, or alternative but equivalent instruction sequences can still trip the test. ABI tests are also sensitive to option defaults and target multilib selection.

## Test/Build Signals
Test success is compile-time only and comes from directives such as /* { dg-final { scan-assembler-times "mov\t|mov.n\t" 20 } } */; /* { dg-final { scan-assembler-times "a15, 8" 2 } } */.
