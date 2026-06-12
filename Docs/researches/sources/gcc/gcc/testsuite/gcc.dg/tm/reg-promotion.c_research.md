# Research: sources/gcc/gcc/testsuite/gcc.dg/tm/reg-promotion.c

## Purpose
This file is a GCC testsuite case for `reg-promotion.c` focused on GNU transactional memory lowering. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. Top-level source comments describe the intent as Test that `count' is not written to unless p->data>0.. It checks how `-fgnu-tm` transforms transactional regions, attributes, memory instrumentation, and diagnostics across front-end and middle-end passes. The visible callable surface centers on func. Compilation is shaped by options such as -fgnu-tm -O2 -fdump-tree-lim2.

## Important APIs/data structures
- Functions declared or defined in the file: func.
- Struct types exposed to parsing or optimization: obj.
- File-scope objects or declaration anchors: count.
- Builtin or TM-specific entry points referenced directly: __transaction_atomic.

## Control flow
Control enters through func when the testcase needs executable code. Visible statement structure includes 1 `if`, 1 `for`. Post-compile control is completed by scan directives such as Cannot hoist conditional load of count because it is in a transaction.

## Dependencies
Builtin semantics are required for __transaction_atomic. Compiler pipeline dependencies are selected with options such as -fgnu-tm -O2 -fdump-tree-lim2. The file depends on `-fgnu-tm`, transactional attributes, and TM-specific middle-end dumps or runtime hooks remaining available.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fgnu-tm -O2 -fdump-tree-lim2. `dg-final` appears 1 time(s) to gate targets or verify the final artifact. Assembler or dump integration is expressed through scan patterns such as Cannot hoist conditional load of count because it is in a transaction. The source path `sources/gcc/gcc/testsuite/gcc.dg/tm/reg-promotion.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Pattern scans over dumps or assembly can fail when internal names, pass dumps, or formatting change. Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. TM cases are especially sensitive to instrumentation naming, memory-access wrapping, and transactional safety analysis.

## Test/build signals
Build/test signal summary: 23 source lines, 461 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), builtin or TM coverage, artifact scan coverage, GNU transactional memory lowering.
