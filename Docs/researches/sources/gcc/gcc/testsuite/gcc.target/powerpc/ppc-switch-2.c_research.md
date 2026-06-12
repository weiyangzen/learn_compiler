# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc-switch-2.c

## Purpose
This testcase checks generated PowerPC assembly for `ppc-switch-2.c`. It specifically probes assembler patterns such as `mtctr`, `bctr`. The file centers on `test_switch`.

## Important APIs/Data Structures
Defines entry points/helpers: `test_switch`. References external declarations: `call`.

## Control Flow
A `switch` statement is present to stress branch lowering or jump-table generation.

## Dependencies
Compilation depends on options such as `-O2 --param case-values-threshold=20`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `mtctr`, `bctr`. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 --param case-values-threshold=20`.
