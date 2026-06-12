# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/struct-ret-check-1.c

## Purpose
This target test captures a GCC backend contract for the listed source file and documents what the DejaGnu harness is expected to validate.

## Important APIs/Data Structures
Functions under test: `foo`, `handle_sigill`, `main`. Target intrinsics/macros: `_asm__()`. State carriers/global data: `int check = 1;`, `bar.rem = 3;`, `bar.quot = 4;`, `dcheck.rem = 1;`. Headers or helper sources: `stdio.h`, `stdlib.h`, `signal.h`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Source-level dependencies: `stdio.h`, `stdlib.h`, `signal.h`. Effective-target requirements: `ilp32`. Key compiler options: `-mstd-struct-return -fno-pie`.

## Integration Points
Harness mode is implicit; the file is consumed as a normal testsuite source or helper include without its own `dg-do` directive. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test deliberately executes handwritten SPARC assembly and signal handling; mismatches between assembler, ABI rules, and runtime environment can produce hard-to-debug failures.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution. Primary build flags: `-mstd-struct-return -fno-pie`. Target gating: `ilp32`.
