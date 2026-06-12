# Research: sources/gcc/gcc/testsuite/gcc.target/i386/minmax-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/minmax-3.c` is a compile-focused x86 backend regression for minmax 3. It uses DejaGnu directives and assembly expectations under options such as "-O2 -mstv".

## Important APIs/Data Structures
- Preprocessor macros: `max, min, CHECK`.
- File-scope state or operands under test: `ssi, usi, sdi, udi`.

## Control Flow
There is little explicit runtime sequencing in the source. The meaningful flow is the testsuite pipeline: preprocess, compile under target-specific options, and compare diagnostics or emitted assembly against directives.

## Dependencies
Direct compile options: `"-O2 -mstv"`.

## Integration Points
The file integrates directly with x86 backend expansion, combine, reload/LRA, and final emission stages.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -mstv"`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
