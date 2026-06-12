# Research: sources/gcc/gcc/testsuite/gcc.target/cris/asm-v10.S

## Purpose
This assembly fixture exists to check that -march=v10 is also recognized. It gives the testsuite a target-controlled instruction stream or include file that the assembler and backend option handling must accept.

## Important APIs/Data Structures
- Included dependencies: `"asm-other.S"`.
- Harness mode: `assemble` with options `"-DOTHER_ISA=10 -march=v10" { target { ! march_option } }`.

## Control Flow
The flow is assembler-driven rather than C-driven. The preprocessor and assembler consume the file, and the testsuite validates successful assembly or the resulting instruction text via dg directives.

## Dependencies
It depends on the GCC DejaGnu testsuite (`dg-do`, `dg-options`, `dg-final`, and related directives) plus the `cris` target backend selected by the path. Local/source dependencies visible in the file are "asm-other.S".

## Integration Points
The case exercises the CRIS backend, especially instruction selection, scheduling, peephole passes, and version-gated assembler output.

## Risks
CRIS results are often tied to ISA-version switches, delay-slot filling, peephole rewrites, and exact assembler text.

## Test/Build Signals
DejaGnu requests `assemble`. Key options are `"-DOTHER_ISA=10 -march=v10" { target { ! march_option } }`.
