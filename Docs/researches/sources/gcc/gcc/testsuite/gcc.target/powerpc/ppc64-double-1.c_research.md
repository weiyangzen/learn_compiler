# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc64-double-1.c

## Purpose
This testcase checks generated PowerPC assembly for `ppc64-double-1.c`. It specifically probes assembler patterns such as `stfd`. The file centers on `d2ll2d`.

## Important APIs/Data Structures
Defines entry points/helpers: `d2ll2d`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Compilation depends on options such as `-O2 -mpowerpc64`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `stfd`. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 -mpowerpc64`.
