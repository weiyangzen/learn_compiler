# Research: sources/gcc/gcc/testsuite/gcc.dg/tm/nested-2.c

## Purpose
This file is a GCC testsuite case for `nested-2.c` focused on GNU transactional memory lowering. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It checks how `-fgnu-tm` transforms transactional regions, attributes, memory instrumentation, and diagnostics across front-end and middle-end passes. The visible callable surface centers on foobar, doit, __attribute__. Compilation is shaped by options such as -fgnu-tm.

## Important APIs/data structures
- Functions declared or defined in the file: foobar, doit, __attribute__.
- GCC attributes under test: transaction_safe, transaction_callable.
- Builtin or TM-specific entry points referenced directly: __transaction_atomic.

## Control flow
Control enters through foobar, doit, __attribute__ when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
Attribute parsing and propagation matter through transaction_safe, transaction_callable. Builtin semantics are required for __transaction_atomic. Compiler pipeline dependencies are selected with options such as -fgnu-tm. The file depends on `-fgnu-tm`, transactional attributes, and TM-specific middle-end dumps or runtime hooks remaining available.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fgnu-tm. `dg-add-options` contributes bind_pic_locally. The source path `sources/gcc/gcc/testsuite/gcc.dg/tm/nested-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. TM cases are especially sensitive to instrumentation naming, memory-access wrapping, and transactional safety analysis.

## Test/build signals
Build/test signal summary: 20 source lines, 327 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-add-options` marker(s), builtin or TM coverage, attribute coverage, GNU transactional memory lowering.
