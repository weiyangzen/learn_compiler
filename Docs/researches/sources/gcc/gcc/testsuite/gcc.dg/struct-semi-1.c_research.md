# Research: sources/gcc/gcc/testsuite/gcc.dg/struct-semi-1.c

## Purpose
This file is a GCC testsuite case for `struct-semi-1.c` focused on structure layout and type-system semantics. It is exercised through the `gcc.dg` DejaGnu harness as a `compile` testcase. It fixes historical behavior around struct declarations, incomplete types, return-by-value rules, empty aggregates, and aliasing-sensitive access.

## Important APIs/data structures
- Struct types exposed to parsing or optimization: s0, s1, s2, s3.
- File-scope objects or declaration anchors: s0.

## Control flow
There is little or no executable surface; the testcase mainly exercises parsing, declaration handling, or post-compile artifact checks. Statement-level control flow is intentionally shallow.

## Dependencies
Beyond those details, the source is mostly self-contained and relies on standard `gcc.dg` directive processing.

## Integration points
`dg-do` contributes compile. `dg-warning` contributes no semicolon at end of struct or union. The source path `sources/gcc/gcc/testsuite/gcc.dg/struct-semi-1.c` integrates through the standard `gcc.dg` testsuite driver rather than a standalone build system target.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or parser recovery changes can break the testcase without a real semantic regression. The general risk is regression drift in the narrow historical behavior the testcase was written to preserve.

## Test/build signals
Build/test signal summary: 19 source lines, 435 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 2 `dg-warning` marker(s), structure layout and type-system semantics.
