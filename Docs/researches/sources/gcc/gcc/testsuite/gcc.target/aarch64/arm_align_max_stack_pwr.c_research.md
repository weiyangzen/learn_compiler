# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/arm_align_max_stack_pwr.c

## Purpose
This compile-only test checks that `__ARM_ALIGN_MAX_STACK_PWR` is honored for stack variables. It forces a local variable to that alignment and then scans the prologue logic for the expected stack-pointer masking sequence.

## Important APIs/Data Structures
The main items are the `align` macro, local variable `x`, and the external `foo`/`bar` calls that keep the stack object live. There are no data structures beyond the aligned scalar. Locally visible functions: `dummy`. Key macros: `align`.

## Control Flow
`dummy` allocates the aligned local, passes its address to `foo`, reads it back through `bar`, and returns the result. The `dg-final` assembler scan checks that the stack-pointer alignment is implemented with an `and` mask matching the expected boundary.

## Dependencies
Dependencies are the predefined macro `__ARM_ALIGN_MAX_STACK_PWR` and the AArch64 prologue/epilogue generator.

## Integration Points
It integrates with stack frame layout and dynamic stack alignment generation on AArch64.

## Risks
Prologue generation can vary with backend refactoring, so the exact mask form is somewhat brittle.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-O1" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler "and\tx\[0-9\]+, x\[0-9\]+, -65536" } } */`.
