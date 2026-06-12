# Research: sources/gcc/gcc/testsuite/gcc.dg/redecl-26.c

## Purpose
This file is a GCC testsuite C testcase for `redecl-26.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: We used to ICE while folding memcpy and memmove. PR c/109619.. It targets language diagnostics and type rules, using compact declarations to lock down exactly when GCC warns, rejects, or accepts borderline constructs.

## Important APIs/data structures
- File-scope objects and declaration anchors: a2.
- GCC builtins referenced directly: __builtin_memcpy, __builtin_memmove.

## Control flow
There is little callable surface; the file mainly triggers parser, diagnostics, or dump checks through declarations and directives. Visible statement structure includes 1 `while`.

## Dependencies
Builtin semantic dependencies: __builtin_memcpy, __builtin_memmove. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-error` contributes redeclared as different kind of symbol. The path `sources/gcc/gcc/testsuite/gcc.dg/redecl-26.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. Builtin folding and front-end special cases are part of the contract, making the file sensitive to expansion and optimization changes. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 14 source lines, 325 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-error` marker(s), builtin coverage.
