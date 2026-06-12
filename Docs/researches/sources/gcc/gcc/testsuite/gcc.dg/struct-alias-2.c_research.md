# Research: sources/gcc/gcc/testsuite/gcc.dg/struct-alias-2.c

## Purpose
This file is a GCC testsuite case for `struct-alias-2.c` focused on structure layout and type-system semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `run` testcase. It fixes historical behavior around struct declarations, incomplete types, return-by-value rules, empty aggregates, and aliasing-sensitive access. The visible callable surface centers on f, f1, f2, __attribute__, g3, Bd, Qd, main. Compilation is shaped by options such as -O2 -std=c23.

## Important APIs/data structures
- Functions declared or defined in the file: f, f1, f2, __attribute__, g3, Bd, Qd, main.
- Struct types exposed to parsing or optimization: foo, bar, arr, fun.
- Union types present in the testcase: baz.
- File-scope objects or declaration anchors: x, c.
- GCC attributes under test: noinline.
- Builtin or TM-specific entry points referenced directly: __builtin_abort.

## Control flow
Control enters through f, f1, f2, __attribute__, g3, Bd, Qd, main when the testcase needs executable code. Visible statement structure includes 6 `if`, 6 `return`. Runtime checks collapse failure handling into `abort`, so any wrong fold or transformation becomes an immediate harness failure. Because this is a run testcase, successful compilation is not enough; the produced binary must preserve the encoded semantic checks.

## Dependencies
Attribute parsing and propagation matter through noinline. Builtin semantics are required for __builtin_abort. Compiler pipeline dependencies are selected with options such as -O2 -std=c23. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes run. `dg-options` contributes -O2 -std=c23. The source path `sources/gcc/gcc/testsuite/gcc.dg/struct-alias-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
Builtin folding or TM lowering behavior is part of the contract, making the file sensitive to front-end and middle-end refactors. Attribute or pragma semantics are central, so propagation and parsing changes can invalidate expectations. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 133 source lines, 2373 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), builtin or TM coverage, attribute coverage, structure layout and type-system semantics.
