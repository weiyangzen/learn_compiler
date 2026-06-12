# Research: sources/gcc/gcc/testsuite/gcc.target/arc/tls-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/tls-3.c` is a compile-only ARC code-generation test for tls 3. It uses DejaGnu directives and assembly scans to pin down backend behavior under "-Os -fPIC".

## Important APIs/Data Structures
- Defined functions: `foo`.
- Named data structures or aliases: `type_c`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (foo). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 0 assembly-related scans.

## Dependencies
Direct compile options: `"-Os -fPIC"`. Effective-target prerequisites: `tls`. Skip conditions: `"" { arc*-*-elf* }`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-Os -fPIC"`.
- `dg-require-effective-target`: `tls`.
- `dg-skip-if`: `"" { arc*-*-elf* }`.
- No `dg-final` assertions are embedded; the signal is successful compile or run completion.
