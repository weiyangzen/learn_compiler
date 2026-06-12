# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sme/locally_streaming_1_scp.c

## Purpose
wrapper test that reuses another SME testcase under different build options; this file exists to rerun the base scenario with altered compiler flags.

## Important APIs/Data Structures
- Variant hook: re-includes `locally_streaming_1.c` so this file inherits the base testcase logic and only changes compile options.

## Control Flow
- The file has almost no local runtime control flow: preprocessing pulls in `locally_streaming_1.c`, so execution and expected assembly come from the included base testcase.

## Dependencies
- Includes: `locally_streaming_1.c`.

## Integration Points
- The file integrates mainly with GCC’s testsuite harness rather than with reusable project code.

## Risks
- Because this file piggybacks on another source file, a change in the included base testcase can silently broaden or narrow what this variant actually covers.

## Test/Build Signals
- Compiler options: `// { dg-options "-O -fomit-frame-pointer -fstack-clash-protection" }`.
