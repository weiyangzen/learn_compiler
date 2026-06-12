# Research: sources/gcc/gcc/testsuite/gcc.target/tic6x/bswapl.c

## Purpose
This TIC6x test covers ABI, instruction selection, library-call avoidance, weak/long-call lowering, or floating-point codegen details specific to the TI C6x backend.

## Important APIs/Data Structures
Functions under test: `foo`, `bar`. Compiler builtins: `__builtin_bswap32`, `__builtin_bswap64`. Target intrinsics/macros: `_builtin_bswap32()`, `_builtin_bswap64()`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Key compiler options: `-O2 -march=c64x+`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The main risk is overfitting to current backend output or target environment assumptions rather than a broader semantic guarantee.

## Test/Build Signals
Assembly must not contain `call`. Primary build flags: `-O2 -march=c64x+`.
