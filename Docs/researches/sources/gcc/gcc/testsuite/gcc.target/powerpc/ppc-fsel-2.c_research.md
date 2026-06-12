# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/ppc-fsel-2.c

## Purpose
This testcase checks generated PowerPC assembly for `ppc-fsel-2.c`. It specifically probes the builtins __builtin_isunordered, __builtin_isless, __builtin_islessequal, __builtin_isgreater; assembler patterns such as `^L`. The file centers on `test_isunordered`, `test_not_isunordered`, `test_isless`, `test_not_isless`.

## Important APIs/Data Structures
Uses compiler builtins: `__builtin_isunordered`, `__builtin_isless`, `__builtin_islessequal`, `__builtin_isgreater`, `__builtin_isgreaterequal`, `__builtin_islessgreater`. Defines entry points/helpers: `test_isunordered`, `test_not_isunordered`, `test_isless`, `test_not_isless`, `test_islessequal`, `test_not_islessequal`, `test_isgreater`, `test_not_isgreater`.

## Control Flow
Each helper is intentionally straight-line so the backend pattern matcher sees a single canonical expression to lower.

## Dependencies
Compilation depends on options such as `-O -mpowerpc-gfxopt -g0 -ffinite-math-only`.

## Integration Points
The file integrates with GCC's `gcc.target/powerpc` DejaGnu suite, so its observable contract is either runtime success or a backend assembly match. The final directives bind this testcase to specific assembler output, making it a guard on RTL expansion and final instruction selection.

## Risks
Assembler regex checks are sensitive to instruction renaming, peephole changes, or alternate but equivalent lowering strategies. Builtin-focused cases can become stale if front-end names remain stable but backend expansion rules or required target flags change.

## Test/Build Signals
DejaGnu action: `compile`. Build success is not enough; the test also expects assembler matches for `^L`. The directives pin optimization/subtarget options to make codegen reproducible: `-O -mpowerpc-gfxopt -g0 -ffinite-math-only`.
