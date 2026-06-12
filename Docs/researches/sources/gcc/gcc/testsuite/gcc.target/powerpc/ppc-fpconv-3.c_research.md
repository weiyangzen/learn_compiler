# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc-fpconv-3.c

## Purpose
This testcase checks generated PowerPC assembly for `ppc-fpconv-3.c`. It specifically probes assembler patterns such as `lfiwax`, `lfiwzx`, `fcfid `; floating-point conversion lowering. The file centers on `int_to_float`, `int_to_double`, `uint_to_float`, `uint_to_double`.

## Important APIs/Data Structures
Defines entry points/helpers: `int_to_float`, `int_to_double`, `uint_to_float`, `uint_to_double`, `llong_to_float`, `llong_to_double`, `ullong_to_float`, `ullong_to_double`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Effective-target gates: `ilp32`, `powerpc_fprs`. Compilation depends on options such as `-O2 -mdejagnu-cpu=power5 -ffast-math`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies. Math-related expectations depend on aggressive optimization semantics, so flag or IEEE-mode changes may alter codegen.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `lfiwax`, `lfiwzx`, `fcfid `, `fcfids `, `fcfidus `, `fcfidu `. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 -mdejagnu-cpu=power5 -ffast-math`.
