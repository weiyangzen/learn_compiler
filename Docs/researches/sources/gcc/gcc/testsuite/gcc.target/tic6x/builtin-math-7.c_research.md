# Research: sources/gcc/gcc/testsuite/gcc.target/tic6x/builtin-math-7.c

## Purpose
This TIC6x test covers ABI, instruction selection, library-call avoidance, weak/long-call lowering, or floating-point codegen details specific to the TI C6x backend.

## Important APIs/Data Structures
Functions under test: `main`. Compiler builtins: `__builtin_abort`, `__builtin_inf`, `__builtin_isinf`. Target intrinsics/macros: `_builtin_abort()`, `_builtin_inf()`, `_builtin_isinf()`, `_imag()`, `_real()`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Additional DejaGnu option sets: `ieee`. Key compiler options: `-O2`.

## Integration Points
Harness mode: `run `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The main risk is overfitting to current backend output or target environment assumptions rather than a broader semantic guarantee.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution. Primary build flags: `-O2`.
