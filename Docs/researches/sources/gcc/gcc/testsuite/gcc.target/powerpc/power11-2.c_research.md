# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/power11-2.c

## Purpose
This testcase compiles a target-specific regression case for `power11-2.c`. It specifically probes Power11-specific instruction selection. The file centers on `__attribute__`.

## Important APIs/Data Structures
Defines entry points/helpers: `__attribute__`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Per-function target attributes: `cpu=power9`, `cpu=power10`, `cpu=power11`. Compilation depends on options such as `-O2`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match.

## Risks
Per-function target attributes raise the risk of mismatches between file-wide options and function-local subtarget selection.

## Test/Build Signals
DejaGnu action: `compile`. The directives pin optimization/subtarget options to make codegen reproducible: `-O2`.
