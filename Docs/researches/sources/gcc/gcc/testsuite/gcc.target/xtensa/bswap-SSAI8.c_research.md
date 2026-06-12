# Research: sources/gcc/gcc/testsuite/gcc.target/xtensa/bswap-SSAI8.c

## Purpose
Checks that repeated byte-swap and rotate/shift patterns reuse the `ssai 8` shifter setup rather than rebuilding it each time.

## Important APIs/Data Structures
Notable entry points are `test_0`, `test_1`. The source explicitly exercises builtins such as `__builtin_bswap32`, `__builtin_stdc_rotate_left`, `__builtin_bswap64`. External callees are used to pin down ABI behavior, call boundaries, or side effects that would otherwise be optimized away.

## Control Flow
The functions are intentionally straight-line or nearly straight-line so the assembly pattern under test is not obscured by unrelated control-flow decisions.

## Dependencies
The file depends on Xtensa-specific options in `/* { dg-options "-O2" } */` plus any target ABI macros, builtins, or external helper symbols named in the body.

## Integration Points
It integrates with Xtensa instruction selection, ABI lowering, and occasionally RTL expansion. The small function bodies are structured so a single missed combine or ABI decision will show up immediately.

## Risks
Most checks are exact assembler or RTL scans, so harmless scheduling, renamed pseudos, or alternative but equivalent instruction sequences can still trip the test. ABI tests are also sensitive to option defaults and target multilib selection.

## Test/Build Signals
Test success is compile-time only and comes from directives such as /* { dg-final { scan-assembler-times "ssai\t8" 7 } } */.
