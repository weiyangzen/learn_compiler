# Research: sources/gcc/gcc/testsuite/gcc.dg/return-type-3.c

## Purpose
This file is a GCC testsuite C testcase for `return-type-3.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: PR optimization/7189 This was a missing warning caused by a cfg cleanup after sibling call optimization. The return clobber insn was cleaned up and the warning was never issued.. It targets language diagnostics and type rules, using compact declarations to lock down exactly when GCC warns, rejects, or accepts borderline constructs. The visible callable surface centers on foo, bar. Scenario-shaping options include -O -foptimize-sibling-calls -Wreturn-type.

## Important APIs/data structures
- Functions declared or defined here: foo, bar.
- `extern` contracts or harness hooks: foo.

## Control flow
Execution and compiler pressure flow through foo, bar. Visible statement structure includes 1 `for`, 1 `return`.

## Dependencies
The testcase expects harness or libc-provided definitions for foo. Compiler-pass dependencies are selected with options such as -O -foptimize-sibling-calls -Wreturn-type. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O -foptimize-sibling-calls -Wreturn-type. `dg-warning` contributes control reaches end of non-void function" "warning for falling off end of non-void function. The path `sources/gcc/gcc/testsuite/gcc.dg/return-type-3.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 14 source lines, 452 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-warning` marker(s).
