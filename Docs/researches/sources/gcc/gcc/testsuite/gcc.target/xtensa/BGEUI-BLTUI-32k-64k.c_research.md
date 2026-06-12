# Research: sources/gcc/gcc/testsuite/gcc.target/xtensa/BGEUI-BLTUI-32k-64k.c

## Purpose
Checks unsigned compare expansion around the 32k and 64k immediate boundaries so expand-time RTL and final branch opcodes stay specialized.

## Important APIs/Data Structures
Notable entry points are `BGEUI_test`, `BLTUI_test`. External callees are used to pin down ABI behavior, call boundaries, or side effects that would otherwise be optimized away.

## Control Flow
Each function contains a small conditional that maps almost directly onto one Xtensa branch pattern, which makes opcode selection the main point of the test.

## Dependencies
The file depends on Xtensa-specific options in `/* { dg-options "-O0 -fdump-rtl-expand" } */` plus any target ABI macros, builtins, or external helper symbols named in the body.

## Integration Points
It integrates with Xtensa instruction selection, ABI lowering, and occasionally RTL expansion. The small function bodies are structured so a single missed combine or ABI decision will show up immediately.

## Risks
Most checks are exact assembler or RTL scans, so harmless scheduling, renamed pseudos, or alternative but equivalent instruction sequences can still trip the test. ABI tests are also sensitive to option defaults and target multilib selection.

## Test/Build Signals
Test success is compile-time only and comes from directives such as /* { dg-final { scan-rtl-dump-times "ubtrue" 2 "expand" } } */; /* { dg-final { scan-assembler-times "bgeui" 1 } } */; /* { dg-final { scan-assembler-times "bltui" 1 } } */.
