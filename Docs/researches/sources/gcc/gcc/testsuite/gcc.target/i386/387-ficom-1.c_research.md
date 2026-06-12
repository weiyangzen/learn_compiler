# Research: sources/gcc/gcc/testsuite/gcc.target/i386/387-ficom-1.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/387-ficom-1.c` is an x87-focused i386 regression. It validates that GCC preserves the intended 387-specific behavior under options such as "-O2 -march=i386 -ffast-math -masm=att" rather than silently rewriting the operation into a different form.

## Important APIs/Data Structures
- Defined functions: `test_f_s, test_d_s, test_ld_s, test_f_i, test_d_i, test_ld_i`.

## Control Flow
The source is organized as isolated helper bodies (test_f_s, test_d_s, test_ld_s, test_f_i, test_d_i, test_ld_i). Each function captures one operand shape, attribute combination, or builtin use, then lets the testsuite validate the emitted code rather than building a larger program.

## Dependencies
Direct `dg-options`: `"-O2 -march=i386 -ffast-math -masm=att"`. Effective-target prerequisites: `ia32`. Skip filters: `"" { *-*-* } { "-march=*" } { "-march=i386" }`.

## Integration Points
The main integration point is the i386/x86 backend, especially x87, 3DNow!, inline asm constraints, and old regression behavior. `dg-final` assembly scans make the emitted textual assembly part of the observable interface.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -march=i386 -ffast-math -masm=att"`.
- `dg-require-effective-target`: `ia32`.
- `dg-skip-if`: `"" { *-*-* } { "-march=*" } { "-march=i386" }`.
- `dg-final` and scan summary: 3 parsed final directive(s), 0 raw assembler scan(s), 3 counted scan(s), 0 negative scan(s), 0 warning marker(s), and 0 error marker(s).
