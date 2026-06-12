# Research: sources/gcc/gcc/testsuite/gcc.dg/rtl/x86_64/different-structs.c

## Purpose
This file is a GCC testsuite RTL testcase for `different-structs.c`. It is exercised through DejaGnu as a `compile { target { { i?86-*-* x86_64-*-*` testcase and keeps its expected behavior close to the source via directives or assertions. It exercises GCC's textual RTL front end or pass hooks, ensuring a specific pass pipeline accepts, rejects, or transforms hand-written RTL in a target-sensitive way. The visible callable surface centers on sqrt, test, entry, crtl.

## Important APIs/data structures
- Functions declared or defined here: sqrt, test, entry, crtl.
- `extern` contracts or harness hooks: sqrt.
- Struct types visible to parsing, layout, debug-info, or optimization checks: foo, bar.
- GCC builtins referenced directly: __builtin_sqrt.

## Control flow
Execution and compiler pressure flow through sqrt, test, entry, crtl. Visible statement structure includes 1 `if`, 1 `for`, 1 `return`. For RTL tests, the apparent flow in the source is partly declarative: GCC parses the embedded RTL function bodies, then specific passes are expected to accept or reject them at the named pipeline stage.

## Dependencies
Builtin semantic dependencies: __builtin_sqrt. The testcase expects harness or libc-provided definitions for sqrt. Because it uses textual RTL, it depends on GCC's RTL reader, pass naming, and target back-end invariants staying compatible with the encoded form.

## Integration points
`dg-do` contributes compile { target { { i?86-*-* x86_64-*-*. The path `sources/gcc/gcc/testsuite/gcc.dg/rtl/x86_64/different-structs.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
Builtin folding and front-end special cases are part of the contract, making the file sensitive to expansion and optimization changes. Textual RTL cases are especially sensitive to pass ordering, target-specific constraints, and the accepted grammar for embedded RTL.

## Test/build signals
Build/test signal summary: 81 source lines, 3712 bytes, 1 `dg-do` marker(s), builtin coverage, RTL reader or pass coverage.
