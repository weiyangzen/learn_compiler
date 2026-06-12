# Research: sources/gcc/gcc/testsuite/gcc.dg/tm/asm-1.c

## Purpose
This file is a GCC testsuite case for `asm-1.c` focused on GNU transactional memory lowering. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It checks how `-fgnu-tm` transforms transactional regions, attributes, memory instrumentation, and diagnostics across front-end and middle-end passes. The visible callable surface centers on asmfunc, __attribute__. Compilation is shaped by options such as -fgnu-tm -O1.

## Important APIs/data structures
- Functions declared or defined in the file: asmfunc, __attribute__.
- GCC attributes under test: transaction_callable.

## Control flow
Control enters through asmfunc, __attribute__ when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
Attribute parsing and propagation matter through transaction_callable. Compiler pipeline dependencies are selected with options such as -fgnu-tm -O1. The file depends on `-fgnu-tm`, transactional attributes, and TM-specific middle-end dumps or runtime hooks remaining available.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fgnu-tm -O1. The source path `sources/gcc/gcc/testsuite/gcc.dg/tm/asm-1.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. TM cases are especially sensitive to instrumentation naming, memory-access wrapping, and transactional safety analysis.

## Test/build signals
Build/test signal summary: 13 source lines, 181 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), attribute coverage, GNU transactional memory lowering.
