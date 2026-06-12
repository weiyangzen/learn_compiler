# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/vis3move-3.c

## Purpose
This SPARC VIS3 test focuses on move/convert instruction selection for integer, float, and double transfers or unary operations that gained dedicated VIS3 sequences.

## Important APIs/Data Structures
Functions under test: `fnegs`, `fnegd`, `fmuls`, `fmuld`, `fsmuld`, `fnsmuld`.

## Control Flow
Control flow is intentionally simple: the file either exposes one or more tiny helpers for assembly scanning or runs a narrow regression scenario in `main()` that aborts on failure. That simplicity keeps backend behavior attributable to one target-specific construct at a time.

## Dependencies
Effective-target requirements: `ilp32`. Key compiler options: `-O1 -mvis3 -mcpu=ultrasparc`. Harness skips/guards: `prevents fsmuld`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
`movwtos\t%` must appear 13 time(s). Assembly must contain `fnegs\t%`. Assembly must contain `fnegd\t%`. Assembly must contain `fmuls\t%`. Assembly must contain `fmuld\t%`. Assembly must contain `fsmuld\t%`. Primary build flags: `-O1 -mvis3 -mcpu=ultrasparc`. Target gating: `ilp32`.
