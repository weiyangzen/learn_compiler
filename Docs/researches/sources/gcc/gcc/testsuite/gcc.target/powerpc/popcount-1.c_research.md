# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/popcount-1.c

## Purpose
This testcase checks generated PowerPC assembly for `popcount-1.c`. It specifically probes the builtins __builtin_popcount; assembler patterns such as `popcntb`, `mullw`; population-count expansion. The file centers on `foo`.

## Important APIs/Data Structures
Uses compiler builtins: `__builtin_popcount`. Defines entry points/helpers: `foo`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Compilation depends on options such as `-O2 -mdejagnu-cpu=power5`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies. Builtin-focused cases can become stale if front-end names remain stable but backend expansion rules or required target flags change.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `popcntb`, `mullw`. The directives pin optimization/subtarget options to make codegen reproducible: `-O2 -mdejagnu-cpu=power5`.
