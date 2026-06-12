# Research: sources/gcc/gcc/testsuite/gcc.dg/tm/irrevocable-6.c

## Purpose
This file is a GCC testsuite case for `irrevocable-6.c` focused on GNU transactional memory lowering. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It checks how `-fgnu-tm` transforms transactional regions, attributes, memory instrumentation, and diagnostics across front-end and middle-end passes. The visible callable surface centers on foo, bar, danger, wildthing. Compilation is shaped by options such as -fgnu-tm -fdump-ipa-tmipa -O.

## Important APIs/data structures
- Functions declared or defined in the file: foo, bar, danger, wildthing.
- File-scope objects or declaration anchors: eee.
- GCC attributes under test: transaction_safe, transaction_unsafe.
- Builtin or TM-specific entry points referenced directly: __transaction_relaxed.

## Control flow
Control enters through foo, bar, danger, wildthing when the testcase needs executable code. Visible statement structure includes 2 `if`. Post-compile control is completed by scan directives such as GTMA_DOES_GO_IRREVOCABLE, bb 3 goes irr, bb 4 goes irr, bb 5 goes irr, and 4 more.

## Dependencies
Attribute parsing and propagation matter through transaction_safe, transaction_unsafe. Builtin semantics are required for __transaction_relaxed. Compiler pipeline dependencies are selected with options such as -fgnu-tm -fdump-ipa-tmipa -O. The file depends on `-fgnu-tm`, transactional attributes, and TM-specific middle-end dumps or runtime hooks remaining available.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fgnu-tm -fdump-ipa-tmipa -O. `dg-final` appears 8 time(s) to gate targets or verify the final artifact. Assembler or dump integration is expressed through scan patterns such as GTMA_DOES_GO_IRREVOCABLE, bb 3 goes irr, bb 4 goes irr, bb 5 goes irr, and 4 more. The source path `sources/gcc/gcc/testsuite/gcc.dg/tm/irrevocable-6.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Pattern scans over dumps or assembly can fail when internal names, pass dumps, or formatting change. Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. TM cases are especially sensitive to instrumentation naming, memory-access wrapping, and transactional safety analysis.

## Test/build signals
Build/test signal summary: 33 source lines, 1030 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 8 `dg-final` marker(s), builtin or TM coverage, attribute coverage, artifact scan coverage, GNU transactional memory lowering.
