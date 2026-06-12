# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc-fma-6.c

## Purpose
This testcase checks generated PowerPC assembly for `ppc-fma-6.c`. It specifically probes the builtins __builtin_fma, __builtin_fmaf; assembler patterns such as `fmadd`, `xsfmadd`; fused multiply-add code generation. The file centers on `builtin_fma`, `builtin_fmaf`.

## Important APIs/Data Structures
Uses compiler builtins: `__builtin_fma`, `__builtin_fmaf`. Defines entry points/helpers: `builtin_fma`, `builtin_fmaf`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Effective-target gates: `ilp32`. Compilation depends on options such as `-O2 -mdejagnu-cpu=power5 -std=c99 -msoft-float`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies. Builtin-focused cases can become stale if front-end names remain stable but backend expansion rules or required target flags change.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `fmadd`, `xsfmadd`. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 -mdejagnu-cpu=power5 -std=c99 -msoft-float`.
