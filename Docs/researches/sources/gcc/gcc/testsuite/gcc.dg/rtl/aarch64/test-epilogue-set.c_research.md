# Research: sources/gcc/gcc/testsuite/gcc.dg/rtl/aarch64/test-epilogue-set.c

## Purpose
This file is a GCC testsuite RTL testcase for `test-epilogue-set.c`. It is exercised through DejaGnu as a `compile { target aarch64-*-*` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Should compile rather than ICE. Compilation requires setting the "epilogue_completed" variable.. It exercises GCC's textual RTL front end or pass hooks, ensuring a specific pass pipeline accepts, rejects, or transforms hand-written RTL in a target-sensitive way. The visible callable surface centers on __RTL, entry, DCE.

## Important APIs/data structures
- Functions declared or defined here: __RTL, entry, DCE.

## Control flow
Execution and compiler pressure flow through __RTL, entry, DCE. Statement-level control flow is intentionally shallow. For RTL tests, the apparent flow in the source is partly declarative: GCC parses the embedded RTL function bodies, then specific passes are expected to accept or reject them at the named pipeline stage.

## Dependencies
Because it uses textual RTL, it depends on GCC's RTL reader, pass naming, and target back-end invariants staying compatible with the encoded form.

## Integration points
`dg-do` contributes compile { target aarch64-*-*. The path `sources/gcc/gcc/testsuite/gcc.dg/rtl/aarch64/test-epilogue-set.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
Textual RTL cases are especially sensitive to pass ordering, target-specific constraints, and the accepted grammar for embedded RTL.

## Test/build signals
Build/test signal summary: 25 source lines, 627 bytes, 1 `dg-do` marker(s), RTL reader or pass coverage.
