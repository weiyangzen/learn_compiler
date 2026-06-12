# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc-target-4.c

## Purpose
This testcase checks generated PowerPC assembly for `ppc-target-4.c`. It specifically probes assembler patterns such as `vaddfp`, `xvaddsp`, `fadds`. The file centers on `av_add`, `vsx_add`, `norm_add`.

## Important APIs/Data Structures
Defines entry points/helpers: `av_add`, `vsx_add`, `norm_add`. Important macros/constants: `SIZE`.

## Control Flow
The control flow includes 3 `for` loop(s), typically to validate each vector lane or array element.

## Dependencies
Headers: `<altivec.h>`. Effective-target gates: `powerpc_fprs`. Compilation depends on options such as `-O2 -ffast-math -mdejagnu-cpu=power5 -mno-altivec -mabi=altivec -fno-unroll-loops`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies. Math-related expectations depend on aggressive optimization semantics, so flag or IEEE-mode changes may alter codegen.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `vaddfp`, `xvaddsp`, `fadds`. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 -ffast-math -mdejagnu-cpu=power5 -mno-altivec -mabi=altivec -fno-unroll-loops`.
