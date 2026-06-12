# Research: sources/gcc/gcc/testsuite/gcc.target/vax/bswapdi-1.c

## Purpose
This VAX target test checks that GCC maps a standard operation or atomic primitive onto the expected VAX instruction form.

## Important APIs/Data Structures
Functions under test: `__bswapdi2`. Target intrinsics/macros: `_attribute__()`, `_bswapdi2()`. Notable typedefs/data layouts: `typedef int DItype __attribute__ ((mode (DI)));`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Key compiler options: ``.

## Integration Points
Harness mode is implicit; the file is consumed as a normal testsuite source or helper include without its own `dg-do` directive. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The main risk is overfitting to current backend output or target environment assumptions rather than a broader semantic guarantee.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution. Primary build flags: ``.
