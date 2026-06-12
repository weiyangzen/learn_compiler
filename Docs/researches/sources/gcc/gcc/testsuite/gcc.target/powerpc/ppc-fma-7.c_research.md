# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc-fma-7.c

## Purpose
This testcase checks generated PowerPC assembly for `ppc-fma-7.c`. It specifically probes assembler patterns such as `fmadd`, `fmsub `, `fmul`; fused multiply-add code generation. The file centers on `fft`.

## Important APIs/Data Structures
Defines entry points/helpers: `fft`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Effective-target gates: `powerpc_altivec`, `powerpc_fprs`. Compilation depends on options such as `-O3 -ftree-vectorize -mdejagnu-cpu=power6 -ffast-math`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies. Math-related expectations depend on aggressive optimization semantics, so flag or IEEE-mode changes may alter codegen.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `fmadd`, `fmsub `, `fmul`, `fadd `. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-O3 -ftree-vectorize -mdejagnu-cpu=power6 -ffast-math`.
