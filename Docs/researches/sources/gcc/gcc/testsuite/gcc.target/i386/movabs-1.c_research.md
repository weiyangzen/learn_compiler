# Research: sources/gcc/gcc/testsuite/gcc.target/i386/movabs-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/movabs-1.c` is a compile-focused x86 backend regression for movabs 1. It uses DejaGnu directives and assembly expectations under options such as "-O2 -masm=intel".

## Important APIs/Data Structures
- Defined functions: `foo`.

## Control Flow
The file is organized as isolated helper routines (`foo`). Each routine encodes one operand shape or backend corner case, and 0 final assembly-scan directives decide whether lowering stayed within the intended instruction pattern.

## Dependencies
Direct compile options: `"-O2 -masm=intel"`. Effective-target prerequisites: `lp64, masm_intel`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-options`: `"-O2 -masm=intel"`.
- `dg-require-effective-target`: `lp64, masm_intel`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
