# Research: sources/gcc/gcc/testsuite/gcc.dg/tm/wrap-2.c

## Purpose
This file is a GCC testsuite case for `wrap-2.c` focused on GNU transactional memory lowering. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It checks how `-fgnu-tm` transforms transactional regions, attributes, memory instrumentation, and diagnostics across front-end and middle-end passes. The visible callable surface centers on f2, f7, g1, g2, g3, g4, g5, g6, and 1 more. Compilation is shaped by options such as -fgnu-tm.

## Important APIs/data structures
- Functions declared or defined in the file: f2, f7, g1, g2, g3, g4, g5, g6, g7.
- Macro definitions that shape generated variants or assertions: W.
- File-scope objects or declaration anchors: i3.
- GCC attributes under test: transaction_wrap(X.

## Control flow
Control enters through f2, f7, g1, g2, g3, g4, g5, g6, and 1 more when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
Preprocessor dependencies are encoded through local macros such as W. Attribute parsing and propagation matter through transaction_wrap(X. Compiler pipeline dependencies are selected with options such as -fgnu-tm. The file depends on `-fgnu-tm`, transactional attributes, and TM-specific middle-end dumps or runtime hooks remaining available.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fgnu-tm. `dg-error` contributes is not compatible, is not a function, undeclared, not an identifier. The source path `sources/gcc/gcc/testsuite/gcc.dg/tm/wrap-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. TM cases are especially sensitive to instrumentation naming, memory-access wrapping, and transactional safety analysis.

## Test/build signals
Build/test signal summary: 16 source lines, 534 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 6 `dg-error` marker(s), macro fixture coverage, attribute coverage, GNU transactional memory lowering.
