# Research: sources/gcc/gcc/testsuite/gcc.dg/rtl/aarch64/subs_adds_sp.c

## Purpose
This file is a GCC testsuite RTL testcase for `subs_adds_sp.c`. It is exercised through DejaGnu as a `compile { target aarch64-*-*` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Tests are: Patterns allow subs/adds with a stack pointer source. define_peephole2's don't generate patterns for subs/adds with a stack pointer destination., These functions used to ICE due to using the stack pointer as a source register.. It exercises GCC's textual RTL front end or pass hooks, ensuring a specific pass pipeline accepts, rejects, or transforms hand-written RTL in a target-sensitive way. The visible callable surface centers on __RTL, entry, use. Scenario-shaping options include -O2.

## Important APIs/data structures
- Functions declared or defined here: __RTL, entry, use.

## Control flow
Execution and compiler pressure flow through __RTL, entry, use. Visible statement structure includes 2 `for`. For RTL tests, the apparent flow in the source is partly declarative: GCC parses the embedded RTL function bodies, then specific passes are expected to accept or reject them at the named pipeline stage.

## Dependencies
Compiler-pass dependencies are selected with options such as -O2. Because it uses textual RTL, it depends on GCC's RTL reader, pass naming, and target back-end invariants staying compatible with the encoded form.

## Integration points
`dg-do` contributes compile { target aarch64-*-*. `dg-options` contributes -O2. `dg-final` appears 4 time(s) to gate execution or validate the final compiler artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/rtl/aarch64/subs_adds_sp.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
Textual RTL cases are especially sensitive to pass ordering, target-specific constraints, and the accepted grammar for embedded RTL.

## Test/build signals
Build/test signal summary: 153 source lines, 4520 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 4 `dg-final` marker(s), RTL reader or pass coverage.
