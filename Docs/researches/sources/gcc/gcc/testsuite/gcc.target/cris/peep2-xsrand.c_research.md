# Research: sources/gcc/gcc/testsuite/gcc.target/cris/peep2-xsrand.c

## Purpose
This target-specific regression test exists to test the "asrandb", "asrandw", "lsrandb" and "lsrandw" peephole2:s trivially. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Defined functions/entry points: `andwlsr, andblsr, andwasr, andbasr`.
- Harness mode: `compile` with options `"-O2"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler=2, scan-assembler-not=1).

## Control Flow
The compiler mainly needs to lower `andwlsr, andblsr, andwasr, andbasr`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path.

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O2"`. Pass/fail is partly determined by dg-final assembler scans.
