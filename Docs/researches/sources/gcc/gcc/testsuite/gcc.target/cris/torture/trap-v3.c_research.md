# Research: sources/gcc/gcc/testsuite/gcc.target/cris/torture/trap-v3.c

## Purpose
This target-specific regression test exists to as trap-1.c but with CPU version specified, including. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Builtins/intrinsics under test: `__builtin_trap`.
- Defined functions/entry points: `do_trap`.
- Harness mode: `compile` with options `"-march=v3"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler=1, scan-assembler-not=2).

## Control Flow
The compiler mainly needs to lower `do_trap`. There is little or no interesting runtime behavior; instead, the test relies on the generated assembly matching the dg-final scan expectations after optimization.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path. It also depends on frontend recognition and backend lowering for __builtin_trap.

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-march=v3"`. Pass/fail is partly determined by dg-final assembler scans.
