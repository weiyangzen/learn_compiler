# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/arm_align_max_pwr.c

## Purpose
This code-generation test verifies that `__ARM_ALIGN_MAX_PWR` expands to the target's maximum supported static alignment and that the assembler reflects the resulting large zero-fill reservations. It uses two global integers aligned to that macro-derived boundary.

## Important APIs/Data Structures
The notable items are the `align` macro, globals `x` and `y`, and the external calls `foo` and `bar` that force the variables to be referenced. There is no special runtime API beyond normal function calls. Locally visible functions: `dummy`. Key macros: `align`.

## Control Flow
`dummy` passes the addresses of `x` and `y` to `foo`, then reads them through `bar`. The semantic body is unimportant; the final assembler scans are what matter, checking the emitted zero-fill sizes for the aligned globals.

## Dependencies
Dependencies are the predefined macro `__ARM_ALIGN_MAX_PWR` and the AArch64 assembler output under `-O1`.

## Integration Points
It integrates with target macro definitions and the backend's handling of highly aligned global objects in assembly output.

## Risks
Because it scans literal zero-fill sizes, any change in assembler emission style or section layout can fail the test without changing alignment semantics.

## Test/Build Signals
Execution mode: `/* { dg-do compile } */`. Target/options gates: `/* { dg-options "-O1" } */`. Assembler/dump checks: `/* { dg-final { scan-assembler-times "zero\t4" 2 } } */`; `/* { dg-final { scan-assembler "zero\t268435452" } } */`.
