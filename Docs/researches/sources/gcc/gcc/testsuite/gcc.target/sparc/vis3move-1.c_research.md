# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/vis3move-1.c

## Purpose
This SPARC VIS3 test focuses on move/convert instruction selection for integer, float, and double transfers or unary operations that gained dedicated VIS3 sequences.

## Important APIs/Data Structures
Functions under test: `test_convert_from_float`, `test_convert_from_double`, `test_convert_to_float`, `test_convert_to_double`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Effective-target requirements: `ilp32`. Key compiler options: `-O1 -mvis3`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
`movstouw\t%` must appear 2 time(s). `movwtos\t%` must appear 2 time(s). Primary build flags: `-O1 -mvis3`. Target gating: `ilp32`.
