# Research: sources/gcc/gcc/testsuite/gcc.target/arc/overflow-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/arc/overflow-2.c` is a compile-only ARC backend test for overflow 2 built around __builtin_sub_overflow, __builtin_sub_overflow_p and checked under options such as "-O1".

## Important APIs/Data Structures
- Defined functions: `sub_overflow, subi_overflow, usub_overflow, usubi_overflow, sub_overflow_p, subi_overflow_p, usub_overflow_p, usubi_overflow_p`.
- Builtins or intrinsics under test: `__builtin_sub_overflow, __builtin_sub_overflow_p`.

## Control Flow
The file is organized as independent, mostly straight-line helper functions (sub_overflow, subi_overflow, usub_overflow, usubi_overflow, sub_overflow_p, subi_overflow_p, usub_overflow_p, usubi_overflow_p). Each helper isolates one operand shape or ABI case, and the testsuite validates the resulting code with 5 assembly-related scans.

## Dependencies
Included headers: `<stdbool.h>, <stdint.h>`. Direct compile options: `"-O1"`.

## Integration Points
Its main integration point is the ARC backend's instruction selection, peephole, and option handling. The final assertions are integrated through `dg-final` assembly scans, so backend output formatting still matters.

## Risks
Instruction-selection tests are brittle when combine, reload, scheduler, or assembler pretty-printing changes. Negative assembly scans can break because of benign instruction renaming or newly introduced aliases.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O1"`.
- `dg-final` checks: 5 parsed directives, including 5 raw scans, 4 counted scans, 1 negative scans, and 0 function-body regex checks.
