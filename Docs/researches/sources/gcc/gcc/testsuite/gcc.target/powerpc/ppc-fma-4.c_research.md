# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc-fma-4.c

## Purpose
This testcase checks generated PowerPC assembly for `ppc-fma-4.c`. It specifically probes the builtins __builtin_fma, __builtin_fmaf; assembler patterns such as `vmaddfp`, `fmadd `, `fmadds`; fused multiply-add code generation. The file centers on `builtin_fma`, `builtin_fms`, `builtin_fnma`, `builtin_fnms`.

## Important APIs/Data Structures
Uses compiler builtins: `__builtin_fma`, `__builtin_fmaf`. Defines entry points/helpers: `builtin_fma`, `builtin_fms`, `builtin_fnma`, `builtin_fnms`, `builtin_fmaf`, `builtin_fmsf`, `builtin_fnmaf`, `builtin_fnmsf`. Important macros/constants: `SIZE`.

## Control Flow
The control flow includes 1 `for` loop(s), typically to validate each vector lane or array element.

## Dependencies
Effective-target gates: `powerpc_altivec`, `powerpc_fprs`. Compilation depends on options such as `-O3 -ftree-vectorize -mdejagnu-cpu=power6 -maltivec -ffast-math -ffp-contract=off -fno-unroll-loops`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies. Builtin-focused cases can become stale if front-end names remain stable but backend expansion rules or required target flags change. Math-related expectations depend on aggressive optimization semantics, so flag or IEEE-mode changes may alter codegen.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `vmaddfp`, `fmadd `, `fmadds`, `fmsub `, `fmsubs`, `fnmadd `. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-O3 -ftree-vectorize -mdejagnu-cpu=power6 -maltivec -ffast-math -ffp-contract=off -fno-unroll-loops`.
