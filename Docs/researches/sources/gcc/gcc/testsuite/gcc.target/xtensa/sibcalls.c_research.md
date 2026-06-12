# Research: sources/gcc/gcc/testsuite/gcc.target/xtensa/sibcalls.c

## Purpose
Ensures sibling-call optimization removes explicit returns across direct, void, indirect, and complex-value calls in call0 ABI mode.

## Important APIs/Data Structures
Notable entry points are `test_0`, `test_1`, `test_2`, `test_3`. External callees are used to pin down ABI behavior, call boundaries, or side effects that would otherwise be optimized away.

## Control Flow
The functions are intentionally straight-line or nearly straight-line so the assembly pattern under test is not obscured by unrelated control-flow decisions.

## Dependencies
The file depends on Xtensa-specific options in `/* { dg-options "-O2 -mabi=call0 -foptimize-sibling-calls" } */` plus any target ABI macros, builtins, or external helper symbols named in the body.

## Integration Points
It integrates with Xtensa instruction selection, ABI lowering, and occasionally RTL expansion. The small function bodies are structured so a single missed combine or ABI decision will show up immediately.

## Risks
Most checks are exact assembler or RTL scans, so harmless scheduling, renamed pseudos, or alternative but equivalent instruction sequences can still trip the test. ABI tests are also sensitive to option defaults and target multilib selection.

## Test/Build Signals
Test success is compile-time only and comes from directives such as /* { dg-final { scan-assembler-not "ret" } } */.
