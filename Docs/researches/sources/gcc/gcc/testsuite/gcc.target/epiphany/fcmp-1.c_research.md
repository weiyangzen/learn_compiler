# Research: sources/gcc/gcc/testsuite/gcc.target/epiphany/fcmp-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/epiphany/fcmp-1.c` is a compile-only epiphany backend regression for fcmp 1. It depends on DejaGnu directives and assembly scans to pin down Epiphany backend, especially interrupt attributes, prologue shaping, and instruction selection under "-Ofast -mno-soft-cmpsf".

## Important APIs/Data Structures
- Defined functions: `test`.

## Control Flow
The source is organized as isolated helper bodies (test). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Included headers or sibling sources: `<math.h>`. Direct `dg-options`: `"-Ofast -mno-soft-cmpsf"`.

## Integration Points
The main integration point is the Epiphany backend, especially interrupt attributes, prologue shaping, and instruction selection.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- `dg-options`: `"-Ofast -mno-soft-cmpsf"`.
- No `dg-final` directives are present; the success signal is a clean compile, assemble, or run according to `dg-do`.
