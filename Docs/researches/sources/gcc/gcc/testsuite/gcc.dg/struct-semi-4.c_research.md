# Research: sources/gcc/gcc/testsuite/gcc.dg/struct-semi-4.c

## Purpose
This file is a GCC testsuite case for `struct-semi-4.c` focused on structure layout and type-system semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It fixes historical behavior around struct declarations, incomplete types, return-by-value rules, empty aggregates, and aliasing-sensitive access. The visible callable surface centers on f.

## Important APIs/data structures
- Functions declared or defined in the file: f.
- Struct types exposed to parsing or optimization: s.

## Control flow
Control enters through f when the testcase needs executable code. Visible statement structure includes 1 `return`.

## Dependencies
Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes compile. `dg-warning` contributes no semicolon. The source path `sources/gcc/gcc/testsuite/gcc.dg/struct-semi-4.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 7 source lines, 249 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-warning` marker(s), structure layout and type-system semantics.
