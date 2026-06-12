# Research: sources/gcc/gcc/testsuite/gcc.dg/tm/wrap-3.c

## Purpose
This file is a GCC testsuite case for `wrap-3.c` focused on GNU transactional memory lowering. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It checks how `-fgnu-tm` transforms transactional regions, attributes, memory instrumentation, and diagnostics across front-end and middle-end passes. The visible callable surface centers on free, wrapper, foo. Compilation is shaped by options such as -fgnu-tm -fdump-tree-optimized.

## Important APIs/data structures
- Functions declared or defined in the file: free, wrapper, foo.
- File-scope objects or declaration anchors: p.
- GCC attributes under test: transaction_wrap (free.
- Builtin or TM-specific entry points referenced directly: __transaction_relaxed.

## Control flow
Control enters through free, wrapper, foo when the testcase needs executable code. Statement-level control flow is intentionally shallow. Post-compile control is completed by scan directives such as free.

## Dependencies
Attribute parsing and propagation matter through transaction_wrap (free. Builtin semantics are required for __transaction_relaxed. Compiler pipeline dependencies are selected with options such as -fgnu-tm -fdump-tree-optimized. The file depends on `-fgnu-tm`, transactional attributes, and TM-specific middle-end dumps or runtime hooks remaining available.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fgnu-tm -fdump-tree-optimized. `dg-final` appears 1 time(s) to gate targets or verify the final artifact. Assembler or dump integration is expressed through scan patterns such as free. The source path `sources/gcc/gcc/testsuite/gcc.dg/tm/wrap-3.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Pattern scans over dumps or assembly can fail when internal names, pass dumps, or formatting change. Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. TM cases are especially sensitive to instrumentation naming, memory-access wrapping, and transactional safety analysis.

## Test/build signals
Build/test signal summary: 16 source lines, 389 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), builtin or TM coverage, attribute coverage, artifact scan coverage, GNU transactional memory lowering.
