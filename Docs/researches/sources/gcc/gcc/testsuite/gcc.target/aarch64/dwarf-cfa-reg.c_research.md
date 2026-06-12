# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/dwarf-cfa-reg.c

## Purpose
This file is a DWARF debug-info emission test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-O0 -gdwarf-2". Its success criterion is tied to assembler shape rather than program output.

## Important APIs/Data Structures
Key functions or function families: foo

## Control Flow
Control flow is intentionally shallow: 1 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are return=1.

## Dependencies
DejaGNU directives used: do, final, options

## Integration Points
The file integrates with the testsuite validation layer through assembler regex scans.

## Risks
Regex-based assembler or dump matching can fail after legitimate scheduling, register-allocation, or comment-format changes even when semantics stay correct. Optimization level is part of the contract here; changing it can alter idiom recognition, inlining, and block layout enough to invalidate the expected pattern.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-O0 -gdwarf-2" `dg-final` checks include scan-assembler ".cfi_restore 30", scan-assembler ".cfi_restore 29", scan-assembler ".cfi_def_cfa_offset 0", scan-assembler "ret".
