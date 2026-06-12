# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/power11-1.c

## Purpose
This testcase compiles a target-specific regression case for `power11-1.c`. It specifically probes Power11-specific instruction selection. The file centers on `foo`.

## Important APIs/Data Structures
Defines entry points/helpers: `foo`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Compilation depends on options such as `-mdejagnu-cpu=power11 -O2`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match.

## Risks
The main risk is false failure from backend code-generation drift rather than functional algorithm complexity.

## Test/Build Signals
DejaGnu action: `compile`. The directives pin optimization/subtarget options to make codegen reproducible: `-mdejagnu-cpu=power11 -O2`.
