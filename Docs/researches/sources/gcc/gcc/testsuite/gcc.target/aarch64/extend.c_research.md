# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/extend.c

## Purpose
This file is a extend/extract combine test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O2". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: ldr_uxtw, ldr_uxtw0, ldr_sxtw, ldr_sxtw0, adddi_uxtw, adddi_uxtw0, adddi_sxtw, adddi_sxtw0, subdi_uxtw, subdi_uxtw0, subdi_sxtw, subdi_sxtw0, and 12 more

## Control Flow
Control flow is intentionally shallow and localized so the backend transformation under test stays easy for the dg harness to observe. Observed structural cues in the source are return=24.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O2" `dg-final` checks include scan-assembler "ldr\tw\[0-9\]+,.*uxtw #?2]", scan-assembler "ldr\tw\[0-9\]+,.*uxtw]", scan-assembler "ldr\tw\[0-9\]+,.*sxtw #?2]", scan-assembler "ldr\tw\[0-9\]+,.*sxtw]", and 20 more.
