# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc-target-1.c

## Purpose
This testcase checks generated PowerPC assembly for `ppc-target-1.c`. It specifically probes the builtins __builtin_copysign; assembler patterns such as `fabs`, `fnabs`, `fsel`. The file centers on `normal1`, `power5`, `power6`, `power6x`.

## Important APIs/Data Structures
Uses compiler builtins: `__builtin_copysign`. Defines entry points/helpers: `normal1`, `power5`, `power6`, `power6x`, `power7`, `power7n`, `normal2`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Effective-target gates: `powerpc_altivec`, `powerpc_fprs`. Per-function target attributes: `cpu=power5`, `cpu=power6`, `cpu=power6x`, `cpu=power7`, `cpu=power7,no-vsx`. Compilation depends on options such as `-O2 -ffast-math -mdejagnu-cpu=power5 -mabi=altivec`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies. Builtin-focused cases can become stale if front-end names remain stable but backend expansion rules or required target flags change. Math-related expectations depend on aggressive optimization semantics, so flag or IEEE-mode changes may alter codegen. Per-function target attributes raise the risk of mismatches between file-wide options and function-local subtarget selection.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `fabs`, `fnabs`, `fsel`, `fcpsgn\|xscpsgndp`. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 -ffast-math -mdejagnu-cpu=power5 -mabi=altivec`.
