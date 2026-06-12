# Research: sources/gcc/gcc/testsuite/gcc.dg/struct-by-value-2.c

## Purpose
This file is a GCC testsuite case for `struct-by-value-2.c` focused on structure layout and type-system semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It fixes historical behavior around struct declarations, incomplete types, return-by-value rules, empty aggregates, and aliasing-sensitive access. The visible callable surface centers on foo, bar.

## Important APIs/data structures
- Functions declared or defined in the file: foo, bar.
- `extern` contracts relied on by the testcase: foo.
- Struct types exposed to parsing or optimization: S.
- File-scope objects or declaration anchors: f2.

## Control flow
Control enters through foo, bar when the testcase needs executable code. Statement-level control flow is intentionally shallow. Runtime checks collapse failure handling into `abort`, so any wrong fold or transformation becomes an immediate harness failure.

## Dependencies
The testcase expects external definitions or ABI contracts for foo. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes compile. The source path `sources/gcc/gcc/testsuite/gcc.dg/struct-by-value-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 15 source lines, 313 bytes, 1 `dg-do` marker(s), structure layout and type-system semantics.
