# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/pcrel-opt-st-hi.c

## Purpose
This testcase checks generated PowerPC assembly for `pcrel-opt-st-hi.c`. It specifically probes assembler patterns such as `R_PPC64_PCREL_OPT`; PC-relative optimization eligibility. The file centers on `store`, `store2`, `store_large`, `store_variable`.

## Important APIs/Data Structures
Defines entry points/helpers: `store`, `store2`, `store_large`, `store_variable`, `store_double`. Important macros/constants: `TYPE`, `LARGE`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Effective-target gates: `powerpc_pcrel`. Compilation depends on options such as `-O2 -mdejagnu-cpu=power10 -mpcrel-opt`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `R_PPC64_PCREL_OPT`. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 -mdejagnu-cpu=power10 -mpcrel-opt`.
