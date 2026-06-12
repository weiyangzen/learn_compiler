# Research: sources/gcc/gcc/testsuite/c-c++-common/gomp/default-2.c

## Purpose
This negative diagnostic test in GCC's `c-c++-common/gomp` suite validates `default(...)` data-sharing rules across task, taskloop, teams, and parallel constructs. It uses `default-2.c` as a focused regression input rather than an application-level example.

## Important APIs/Data Structures
Primary OpenMP surface area: `task`, `taskloop`, `teams`, `parallel`. Local helper/API symbols: `foo`.

## Control Flow
The source primarily routes control through `foo`. The test's real control flow is the compiler pipeline: parse `task`, `taskloop`, `teams`, `parallel`, then check 16 expected compile-time errors.

## Dependencies
Requires GCC front-end OpenMP parsing for C and/or C++ in `gcc/testsuite/c-c++-common/gomp`. Files expecting `sorry, unimplemented` messages depend on current front-end feature-gating rather than runtime support.

## Integration Points
The file integrates with the shared GCC/OpenMP regression harness through inline DejaGnu directives instead of auxiliary test drivers.

## Risks
The main regression risk is diagnostic drift: wording, timing, or recovery behavior may change even when semantics remain correct.

## Test/Build Signals
The file encodes 16 expected `dg-error` diagnostics. Feature-status expectations add 8 `dg-message` checks.
