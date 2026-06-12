# Research: sources/gcc/gcc/testsuite/gcc.target/arc/interrupt-10.c

## Purpose
This file is an ARC interrupt-handling regression. It checks that function attributes such as `interrupt` or `firq` produce the right prologue/epilogue or return instruction sequence for the selected ARC subtarget.

## Important APIs/data structures
Named functions or wrappers include will_trig_exception, defined, interrupt, isr_0. Instruction mnemonics referenced by directives include j., rtie, blink, fp, r30, r24, r22, r20, r18, r16, r14, r12, and 9 more.

## Control flow
The executable body is intentionally tiny, often just an empty handler or a single arithmetic statement. The real control-flow contract is in the function attribute and the backend-generated entry/return sequence that the assembler checks enforce.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
The file integrates ARC front-end attributes with backend prologue/epilogue generation, return instruction choice, and subtarget-specific calling-convention rules.

## Risks
The main risk is ABI breakage in generated handlers: a wrong return instruction, missing save/restore, or subtarget-specific attribute mismatch can compile cleanly yet produce unusable interrupt code.

## Test/build signals
`dg-do`: none. `dg-options`: "-O2". `dg-final` checks: 23 directive(s), including { dg-final { scan-assembler-times "j.*\[ilink1\]" 1 { target { arc6xx } } } }, { dg-final { scan-assembler-times "rtie" 1 { target { ! { arc6xx } } } } }, { dg-final { scan-assembler-times "blink" 2 } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
