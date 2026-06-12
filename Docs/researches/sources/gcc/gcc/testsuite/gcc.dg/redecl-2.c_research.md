# Research: sources/gcc/gcc/testsuite/gcc.dg/redecl-2.c

## Purpose
This file is a GCC testsuite C testcase for `redecl-2.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Test for multiple declarations of an identifier at same block scope: only valid case is all extern., Origin: Joseph Myers <jsm@polyomino.org.uk>. It targets language diagnostics and type rules, using compact declarations to lock down exactly when GCC warns, rejects, or accepts borderline constructs. The visible callable surface centers on fa0, fa1, fa2, fa3, fa4, fa5, fa6, fa7, and 1 more.

## Important APIs/data structures
- Functions declared or defined here: fa0, fa1, fa2, fa3, fa4, fa5, fa6, fa7, fa8.
- `extern` contracts or harness hooks: a2, a5, a6, a7, a8.

## Control flow
Execution and compiler pressure flow through fa0, fa1, fa2, fa3, fa4, fa5, fa6, fa7, and 1 more. Visible statement structure includes 1 `for`. The source also contains 1 `case` label(s), which often matter for branch prediction or switch lowering tests.

## Dependencies
The testcase expects harness or libc-provided definitions for a2, a5, a6, a7, a8. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-error` contributes redeclaration, follows declaration with no linkage, follows extern declaration. `dg-message` contributes note: previous declaration. The path `sources/gcc/gcc/testsuite/gcc.dg/redecl-2.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 68 source lines, 1411 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 8 `dg-error` marker(s), 8 `dg-message` marker(s).
