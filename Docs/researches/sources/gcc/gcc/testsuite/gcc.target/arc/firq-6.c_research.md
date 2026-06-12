# Research: sources/gcc/gcc/testsuite/gcc.target/arc/firq-6.c

## Purpose
This file is an ARC interrupt-handling regression. It checks that function attributes such as `interrupt` or `firq` produce the right prologue/epilogue or return instruction sequence for the selected ARC subtarget.

## Important APIs/data structures
Named functions or wrappers include interrupt, handler1, volatile.

## Control flow
The executable body is intentionally tiny, often just an empty handler or a single arithmetic statement. The real control-flow contract is in the function attribute and the backend-generated entry/return sequence that the assembler checks enforce.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
The file integrates ARC front-end attributes with backend prologue/epilogue generation, return instruction choice, and subtarget-specific calling-convention rules.

## Risks
The main risk is ABI breakage in generated handlers: a wrong return instruction, missing save/restore, or subtarget-specific attribute mismatch can compile cleanly yet produce unusable interrupt code.

## Test/build signals
`dg-do`: compile. `dg-options`: "-O2 -mll64 -mrgf-banked-regs=32". `dg-final` checks: 1 directive(s), including { dg-final { scan-assembler-not "(s|l)(t|d)d.*r\[0-9\]+,\\\[sp,\[0-9\]+\\\]" } }. Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
