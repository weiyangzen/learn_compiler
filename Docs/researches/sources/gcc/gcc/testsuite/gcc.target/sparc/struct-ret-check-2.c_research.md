# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/struct-ret-check-2.c

## Purpose
This target test captures a GCC backend contract for the listed source file and documents what the DejaGnu harness is expected to validate.

## Important APIs/Data Structures
Functions under test: `bar`, `foo`, `main`. Target intrinsics/macros: `_attribute__()`. State carriers/global data: `struct S s = { 0, 2, 3 };`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Effective-target requirements: `ilp32`. Key compiler options: `-O -mstd-struct-return`.

## Integration Points
Harness mode: `run `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The main risk is overfitting to current backend output or target environment assumptions rather than a broader semantic guarantee.

## Test/Build Signals
No explicit final scan directives are present; behavior is validated by compilation or runtime execution. Primary build flags: `-O -mstd-struct-return`. Target gating: `ilp32`.
