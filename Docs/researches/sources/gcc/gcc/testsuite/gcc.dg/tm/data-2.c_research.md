# Research: sources/gcc/gcc/testsuite/gcc.dg/tm/data-2.c

## Purpose
This file is a GCC testsuite case for `data-2.c` focused on GNU transactional memory lowering. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. Top-level source comments describe the intent as Test read and write on all basic types.. It checks how `-fgnu-tm` transforms transactional regions, attributes, memory instrumentation, and diagnostics across front-end and middle-end passes. The visible callable surface centers on fill, f. Compilation is shaped by options such as -fgnu-tm.

## Important APIs/data structures
- Functions declared or defined in the file: fill, f.
- `extern` contracts relied on by the testcase: fill.
- Struct types exposed to parsing or optimization: S.
- File-scope objects or declaration anchors: g.
- Builtin or TM-specific entry points referenced directly: __transaction_atomic.

## Control flow
Control enters through fill, f when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
Builtin semantics are required for __transaction_atomic. The testcase expects external definitions or ABI contracts for fill. Compiler pipeline dependencies are selected with options such as -fgnu-tm. The file depends on `-fgnu-tm`, transactional attributes, and TM-specific middle-end dumps or runtime hooks remaining available.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fgnu-tm. The source path `sources/gcc/gcc/testsuite/gcc.dg/tm/data-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. TM cases are especially sensitive to instrumentation naming, memory-access wrapping, and transactional safety analysis.

## Test/build signals
Build/test signal summary: 22 source lines, 268 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), builtin or TM coverage, GNU transactional memory lowering.
