# Research: sources/gcc/gcc/testsuite/gcc.dg/constructor-2.c

## Purpose
This file is a GCC testsuite directive-driven GCC regression case for `constructor-2.c`. Its primary harness contract is compile { target init_priority under DejaGnu. The visible executable or macro entry surface centers on f, constructor, g, destructor.

## Important APIs/data structures
- Function-like entry points or invoked helpers: f, constructor, g, destructor.
- Attributes exercised directly: constructor (140, constructor, destructor (140, destructor.

## Control flow
Interesting behavior is reached through f, constructor, g, destructor. There is little statement-level flow beyond one-shot setup or direct validation.

## Dependencies
Attribute syntax participates via constructor (140, constructor, destructor (140, destructor.

## Integration points
`dg-do` contributes compile { target init_priority. The path `sources/gcc/gcc/testsuite/gcc.dg/constructor-2.c` is integrated through standard `gcc.dg` directive-driven compilation or execution.

## Risks
Attribute parsing and propagation are involved, which makes the result sensitive to front-end semantic changes.

## Test/build signals
Build/test signal summary: 7 source lines, 254 bytes, 1 `dg-do` markers, 1 `dg-options` markers, attribute coverage, directive-driven gcc.dg coverage.
