# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/builtin_apply-1.c

## Purpose
This file is a AArch64 builtin lowering test in GCC's AArch64 testsuite. It drives a `compile` test with compiler options "-mgeneral-regs-only".

## Important APIs/Data Structures
Compiler builtins: __builtin_apply Key functions or function families: foo

## Control Flow
Control flow is intentionally shallow: 1 small function bodies are used as independent probes so GCC's optimizer cannot hide the code shape being checked. Observed structural cues in the source are if=1.

## Dependencies
DejaGNU directives used: do, options

## Integration Points
Integration is primarily through the DejaGNU harness: compile/link/run the file with AArch64-specific options and inspect the emitted diagnostics or assembly.

## Risks
ABI-adjacent builtins and varargs paths are historically fragile because small calling-convention changes can surface as backend regressions.

## Test/Build Signals
`dg-do`: compile `dg-options`: "-mgeneral-regs-only"
