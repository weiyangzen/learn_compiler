# Research: sources/gcc/gcc/testsuite/gcc.dg/struct-empty-2.c

## Purpose
This file is a GCC testsuite case for `struct-empty-2.c` focused on structure layout and type-system semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It fixes historical behavior around struct declarations, incomplete types, return-by-value rules, empty aggregates, and aliasing-sensitive access. Compilation is shaped by options such as -pedantic.

## Important APIs/data structures
- Struct types exposed to parsing or optimization: s0, s1.
- Union types present in the testcase: u0, u1.

## Control flow
There is little or no executable surface; the testcase mainly exercises parsing, declaration handling, or post-compile artifact checks. Statement-level control flow is intentionally shallow.

## Dependencies
Compiler pipeline dependencies are selected with options such as -pedantic. Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -pedantic. `dg-warning` contributes struct has no members, union has no members, struct has no named members, union has no named members. The source path `sources/gcc/gcc/testsuite/gcc.dg/struct-empty-2.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 10 source lines, 457 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 4 `dg-warning` marker(s), structure layout and type-system semantics.
