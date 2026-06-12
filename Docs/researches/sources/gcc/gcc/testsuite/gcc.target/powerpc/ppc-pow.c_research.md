# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc-pow.c

## Purpose
This testcase checks generated PowerPC assembly for `ppc-pow.c`. It specifically probes the builtins __builtin_pow; assembler patterns such as `fsqrt`, `fmul`, `bl?\[\\. \]+pow`. The file centers on `do_pow_0_75_default`, `do_pow_0_5_default`, `do_pow_0_75_nosqrt`, `do_pow_0_5_nosqrt`.

## Important APIs/Data Structures
Uses compiler builtins: `__builtin_pow`. Defines entry points/helpers: `do_pow_0_75_default`, `do_pow_0_5_default`, `do_pow_0_75_nosqrt`, `do_pow_0_5_nosqrt`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Effective-target gates: `powerpc_fprs`. Compilation depends on options such as `-O2 -ffast-math -mdejagnu-cpu=power6 -mno-vsx -mno-altivec`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies. Builtin-focused cases can become stale if front-end names remain stable but backend expansion rules or required target flags change. Math-related expectations depend on aggressive optimization semantics, so flag or IEEE-mode changes may alter codegen.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `fsqrt`, `fmul`, `bl?\[\\. \]+pow`, `bl?\[\\. \]+sqrt`. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 -ffast-math -mdejagnu-cpu=power6 -mno-vsx -mno-altivec`.
