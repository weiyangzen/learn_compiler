# Research: sources/gcc/gcc/testsuite/gcc.dg/tm/alias-2.c

## Purpose
This file is a GCC testsuite case for `alias-2.c` focused on GNU transactional memory lowering. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It checks how `-fgnu-tm` transforms transactional regions, attributes, memory instrumentation, and diagnostics across front-end and middle-end passes. The visible callable surface centers on tootsie_roll, foo. Compilation is shaped by options such as -fgnu-tm -fdump-tree-ealias-details -O.

## Important APIs/data structures
- Functions declared or defined in the file: tootsie_roll, foo.
- Macro definitions that shape generated variants or assertions: TM_LOAD, TM_STORE.
- Struct types exposed to parsing or optimization: mystruct_type.
- Typedef aliases that pin ABI, builtin typing, or parser behavior: ptrcast.
- File-scope objects or declaration anchors: pp, ui.
- GCC attributes under test: transaction_wrap (candy.
- Builtin or TM-specific entry points referenced directly: __builtin__ITM_RU4, __builtin__ITM_WU4, __builtin__ITM_RU8, __builtin__ITM_WU8.

## Control flow
Control enters through tootsie_roll, foo when the testcase needs executable code. Visible statement structure includes 1 `if`. Post-compile control is completed by scan directives such as ui\..* = .*same as mystruct, mystruct.*ESCAPED, pp = .*same as mystruct.

## Dependencies
Preprocessor dependencies are encoded through local macros such as TM_LOAD, TM_STORE. Attribute parsing and propagation matter through transaction_wrap (candy. Builtin semantics are required for __builtin__ITM_RU4, __builtin__ITM_WU4, __builtin__ITM_RU8, __builtin__ITM_WU8. Compiler pipeline dependencies are selected with options such as -fgnu-tm -fdump-tree-ealias-details -O. The file depends on `-fgnu-tm`, transactional attributes, and TM-specific middle-end dumps or runtime hooks remaining available.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fgnu-tm -fdump-tree-ealias-details -O. `dg-final` appears 3 time(s) to gate targets or verify the final artifact. Assembler or dump integration is expressed through scan patterns such as ui\..* = .*same as mystruct, mystruct.*ESCAPED, pp = .*same as mystruct. The source path `sources/gcc/gcc/testsuite/gcc.dg/tm/alias-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Pattern scans over dumps or assembly can fail when internal names, pass dumps, or formatting change. Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. TM cases are especially sensitive to instrumentation naming, memory-access wrapping, and transactional safety analysis.

## Test/build signals
Build/test signal summary: 41 source lines, 945 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 3 `dg-final` marker(s), macro fixture coverage, builtin or TM coverage, attribute coverage, artifact scan coverage, GNU transactional memory lowering.
