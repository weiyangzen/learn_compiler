# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc-sdata-2.c

## Purpose
This testcase checks generated PowerPC assembly for `ppc-sdata-2.c`. It specifically probes assembler patterns such as `\\.section\[ \t\]\\.sdata,`, `\\.section\[ \t\]\\.sdata2,`, `sdat@sdarel\\(13\\)`. The file centers on `test`.

## Important APIs/Data Structures
Defines entry points/helpers: `test`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Effective-target gates: `nonpic`. Compilation depends on options such as `-O2 -fno-common -G 8 -msdata=sysv`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `\\.section\[ \t\]\\.sdata,`, `\\.section\[ \t\]\\.sdata2,`, `sdat@sdarel\\(13\\)`, `sdat2@sdarel\\(13\\)`. Execution is gated by target capability checks, so skipped results are expected on unsupported hardware/configurations. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 -fno-common -G 8 -msdata=sysv`.
