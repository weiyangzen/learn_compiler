# Research: sources/gcc/gcc/testsuite/gcc.target/xtensa/check_zero_byte.c

## Purpose
Captures the classic zero-byte detection idiom so Xtensa synthesizes the constants without extra `movi` noise.

## Important APIs/Data Structures
Notable entry points are `check_zero_byte`.

## Control Flow
The functions are intentionally straight-line or nearly straight-line so the assembly pattern under test is not obscured by unrelated control-flow decisions.

## Dependencies
The file depends on Xtensa-specific options in `/* { dg-options "-O" } */` plus any target ABI macros, builtins, or external helper symbols named in the body.

## Integration Points
It integrates with Xtensa instruction selection, ABI lowering, and occasionally RTL expansion. The small function bodies are structured so a single missed combine or ABI decision will show up immediately.

## Risks
Most checks are exact assembler or RTL scans, so harmless scheduling, renamed pseudos, or alternative but equivalent instruction sequences can still trip the test. ABI tests are also sensitive to option defaults and target multilib selection.

## Test/Build Signals
Test success is compile-time only and comes from directives such as /* { dg-final { scan-assembler-not "movi" } } */.
