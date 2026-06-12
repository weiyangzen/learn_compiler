# Research: sources/gcc/gcc/testsuite/gcc.target/cris/sync-4s.c

## Purpose
This target-specific regression test exists to check that we don't get alignment-checking code, short. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Included dependencies: `"sync-1.c"`.
- Harness mode: `compile` with options `"-O2 -Dtype=short -mno-trap-unaligned-atomic"`.
- Backend assertions are expressed through dg-final scan directives (scan-assembler-not=4).

## Control Flow
Control flow is intentionally minimal. The file exists primarily as compiler input, with the real pass/fail signal coming from whether the backend accepts it and whether the surrounding DejaGnu directives match the generated result.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path. Local/source dependencies visible in the file are "sync-1.c".

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text. The scan-based oracle is brittle if instruction spelling or harmless scheduling changes.

## Test/Build Signals
DejaGnu requests `compile`. Key options are `"-O2 -Dtype=short -mno-trap-unaligned-atomic"`. Pass/fail is partly determined by dg-final assembler scans.
