# Research: sources/gcc/gcc/testsuite/gcc.target/cris/rld-legit1.c

## Purpose
This target-specific regression test exists to check that we don't get unnecessary insns due to reload using more insns than needed due to reloading of more locations than needed. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Defined functions/entry points: `f`.
- Harness options: `-O2`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-not=2).

## Control Flow
The compiler mainly needs to lower `f`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path.

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
Key options are `-O2`. Pass/fail is partly determined by dg-final assembler scans.
