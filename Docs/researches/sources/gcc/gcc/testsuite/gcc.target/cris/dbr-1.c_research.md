# Research: sources/gcc/gcc/testsuite/gcc.target/cris/dbr-1.c

## Purpose
This target-specific regression test exists to check that delayed-branch-slot is able to fill a trivially fillable slot. The xfail is due to the "move.d [$r10+4],$r10" not being split up into "addq 4,$r10" and "move.d [$r10],$r10"; both slottable and of the same actual cost in size and cycles as the unsplit insn. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Harness mode: `compile` with options `"-O2"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-not=1).

## Control Flow
Control flow is intentionally minimal. The file exists primarily as compiler input, with the real pass/fail signal coming from whether the backend accepts it and whether the surrounding DejaGnu directives match the generated result.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path.

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O2"`. Pass/fail is partly determined by dg-final assembler scans.
