# Research: sources/gcc/gcc/testsuite/gcc.dg/tm/props-2.c

## Purpose
This file is a GCC testsuite case for `props-2.c` focused on GNU transactional memory lowering. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. Top-level source comments describe the intent as Test that irrevocability gets set for the obvious case.. It checks how `-fgnu-tm` transforms transactional regions, attributes, memory instrumentation, and diagnostics across front-end and middle-end passes. The visible callable surface centers on crap, foo. Compilation is shaped by options such as -fgnu-tm -fdump-ipa-tmipa.

## Important APIs/data structures
- Functions declared or defined in the file: crap, foo.
- `extern` contracts relied on by the testcase: crap.
- File-scope objects or declaration anchors: global, george.
- GCC attributes under test: transaction_unsafe.
- Builtin or TM-specific entry points referenced directly: __transaction_relaxed.

## Control flow
Control enters through crap, foo when the testcase needs executable code. Statement-level control flow is intentionally shallow. Post-compile control is completed by scan directives such as GTMA_MAY_ENTER_IRREVOCABLE.

## Dependencies
Attribute parsing and propagation matter through transaction_unsafe. Builtin semantics are required for __transaction_relaxed. The testcase expects external definitions or ABI contracts for crap. Compiler pipeline dependencies are selected with options such as -fgnu-tm -fdump-ipa-tmipa. The file depends on `-fgnu-tm`, transactional attributes, and TM-specific middle-end dumps or runtime hooks remaining available.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fgnu-tm -fdump-ipa-tmipa. `dg-final` appears 1 time(s) to gate targets or verify the final artifact. Assembler or dump integration is expressed through scan patterns such as GTMA_MAY_ENTER_IRREVOCABLE. The source path `sources/gcc/gcc/testsuite/gcc.dg/tm/props-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Pattern scans over dumps or assembly can fail when internal names, pass dumps, or formatting change. Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. TM cases are especially sensitive to instrumentation naming, memory-access wrapping, and transactional safety analysis.

## Test/build signals
Build/test signal summary: 20 source lines, 382 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), builtin or TM coverage, attribute coverage, artifact scan coverage, GNU transactional memory lowering.
