# Research: sources/gcc/gcc/testsuite/gcc.dg/struct-parse-2.c

## Purpose
This file is a GCC testsuite case for `struct-parse-2.c` focused on structure layout and type-system semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. Top-level source comments describe the intent as PR c/35437. It fixes historical behavior around struct declarations, incomplete types, return-by-value rules, empty aggregates, and aliasing-sensitive access. The visible callable surface centers on foo.

## Important APIs/data structures
- Functions declared or defined in the file: foo.
- Struct types exposed to parsing or optimization: A.

## Control flow
Control enters through foo when the testcase needs executable code. Statement-level control flow is intentionally shallow.

## Dependencies
Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes compile. `dg-error` contributes has incomplete type. The source path `sources/gcc/gcc/testsuite/gcc.dg/struct-parse-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 13 source lines, 158 bytes, 1 `dg-do` marker(s), 1 `dg-error` marker(s), structure layout and type-system semantics.
