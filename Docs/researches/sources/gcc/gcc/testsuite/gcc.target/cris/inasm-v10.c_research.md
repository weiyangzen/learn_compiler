# Research: sources/gcc/gcc/testsuite/gcc.target/cris/inasm-v10.c

## Purpose
This target-specific regression test exists to check that -march=v10 is also recognized. It keeps that behavior pinned against future backend changes.

## Important APIs/Data Structures
- Included dependencies: `"inasm-other.c"`.
- Harness mode: `assemble` with options `"-DOTHER_ISA=10 -march=v10" { target { ! march_option } }`.

## Control Flow
Control flow is intentionally minimal. The file exists primarily as compiler input, with the real pass/fail signal coming from whether the backend accepts it and whether the surrounding DejaGnu directives match the generated result.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path. Local/source dependencies visible in the file are "inasm-other.c".

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text.

## Test/Build Signals
DejaGnu requests `assemble`. Key options are `"-DOTHER_ISA=10 -march=v10" { target { ! march_option } }`.
