# Research: sources/gcc/gcc/testsuite/gcc.target/xtensa/mabi-call0.c

## Purpose
Confirms that `-mabi=call0` defines the expected macro and avoids windowed-ABI prologue/epilogue instructions.

## Important APIs/Data Structures
Notable entry points are `foo`.

## Control Flow
The functions are intentionally straight-line or nearly straight-line so the assembly pattern under test is not obscured by unrelated control-flow decisions.

## Dependencies
The file depends on Xtensa-specific options in `/* { dg-options "-mabi=call0" } */` plus any target ABI macros, builtins, or external helper symbols named in the body.

## Integration Points
It integrates with Xtensa instruction selection, ABI lowering, and occasionally RTL expansion. The small function bodies are structured so a single missed combine or ABI decision will show up immediately.

## Risks
Most checks are exact assembler or RTL scans, so harmless scheduling, renamed pseudos, or alternative but equivalent instruction sequences can still trip the test. ABI tests are also sensitive to option defaults and target multilib selection.

## Test/Build Signals
Test success is compile-time only and comes from directives such as /* { dg-final { scan-assembler-not "entry" } } */; /* { dg-final { scan-assembler-not "retw" } } */.
