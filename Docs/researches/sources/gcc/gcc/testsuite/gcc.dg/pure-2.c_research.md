# Research: sources/gcc/gcc/testsuite/gcc.dg/pure-2.c

## Purpose
This file is a GCC testsuite C testcase for `pure-2.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. It preserves a narrow historical compiler behavior using inline DejaGnu directives, compact source patterns, and sometimes runtime checks. The visible callable surface centers on extern_const, __attribute__, foo3, foo2. Scenario-shaping options include -O2 -Wsuggest-attribute=pure -fno-finite-loops.

## Important APIs/data structures
- Functions declared or defined here: extern_const, __attribute__, foo3, foo2.
- `extern` contracts or harness hooks: extern_const, v, __attribute__.
- File-scope objects and declaration anchors: v.
- GCC attributes under test: pure, noinline.

## Control flow
Execution and compiler pressure flow through extern_const, __attribute__, foo3, foo2. Visible statement structure includes 3 `for`, 6 `return`.

## Dependencies
Attribute parsing and propagation matter via pure, noinline. The testcase expects harness or libc-provided definitions for extern_const, v, __attribute__. Compiler-pass dependencies are selected with options such as -O2 -Wsuggest-attribute=pure -fno-finite-loops. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -Wsuggest-attribute=pure -fno-finite-loops. `dg-add-options` contributes bind_pic_locally. `dg-warning` contributes pure" "detect pure candidate" { target *-*-*, pure\[^\n\]* normally" "detect pure candidate. `dg-bogus` contributes normally" "detect pure candidate. The path `sources/gcc/gcc/testsuite/gcc.dg/pure-2.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. Attribute semantics are central, so parser or propagation refactors can invalidate expectations. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 58 source lines, 1487 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-add-options` marker(s), 5 `dg-warning` marker(s), 3 `dg-bogus` marker(s), attribute coverage.
