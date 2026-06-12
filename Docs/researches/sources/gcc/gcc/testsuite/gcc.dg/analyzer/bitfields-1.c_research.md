# Research: sources/gcc/gcc/testsuite/gcc.dg/analyzer/bitfields-1.c

## Purpose
This file is a GCC analyzer testsuite input focused on bitfield reads/writes and whether the analyzer preserves field precision across updates. It encodes the scenario through `test_1`, `test_2`, `test_3`, `test_4`, `test_5`. The expected signal is expressed through diagnostics such as `"TRUE"`; `"TRUE"`; `"TRUE"`; `"TRUE"`; `"TRUE"`.

## Important APIs/Data Structures
Defined functions: `test_1`, `test_2`, `test_3`, `test_4`, `test_5`. Named data structures/types: `struct st1`, `struct st3`, `struct st4`, `struct st5`, `typedef u8`, `typedef u16`, `typedef u32`. Notable called APIs/builtins: `__analyzer_eval`. Analyzer-only hooks: `__analyzer_eval`.

## Control Flow
The scenario is split across 5 defined functions, led by `test_1`, `test_2`, `test_3`, `test_4`, `test_5`.

## Dependencies
Includes: `analyzer-decls.h`. Quoted local/test headers are part of the file contract: `analyzer-decls.h`.

## Integration Points
Analyzer intrinsics in use: `__analyzer_eval`. DejaGnu expectations are attached inline through `dg-warning` directives. `analyzer-decls.h` supplies test-only analyzer hooks used to assert facts or dump internal state.

## Risks
The main risk is a subtle analyzer behavior change that alters path feasibility or symbolic values without producing a normal compile failure.

## Test/Build Signals
dg-warning: `"TRUE"`; `"TRUE"`; `"TRUE"`; `"TRUE"`; `"TRUE"`.
