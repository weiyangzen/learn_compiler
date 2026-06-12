# Research: sources/gcc/gcc/testsuite/gcc.target/cris/sync-1-v10.c

## Purpose
This target-specific regression test exists to check that we can assemble both base atomic variants. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Included dependencies: `"sync-1.c"`.
- Harness mode: `assemble` with options `"-O2 -march=v10" { target { ! march_option } }`.

## Control Flow
Control flow is intentionally minimal. The file exists primarily as compiler input, with the real pass/fail signal coming from whether the backend accepts it and whether the surrounding DejaGnu directives match the generated result.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path. Local/source dependencies visible in the file are "sync-1.c".

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text.

## Test/Build Signals
DejaGnu requests `assemble`. Key options are `"-O2 -march=v10" { target { ! march_option } }`.
