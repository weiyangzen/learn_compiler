# Research: sources/gcc/gcc/testsuite/gcc.dg/redecl-13.c

## Purpose
This file is a GCC testsuite C testcase for `redecl-13.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Some incompatible external linkage declarations were not diagnosed. Bug 21342., Origin: Joseph Myers <joseph@codesourcery.com>. It targets language diagnostics and type rules, using compact declarations to lock down exactly when GCC warns, rejects, or accepts borderline constructs. The visible callable surface centers on f.

## Important APIs/data structures
- Functions declared or defined here: f.
- File-scope objects and declaration anchors: a.

## Control flow
Execution and compiler pressure flow through f. Visible statement structure includes 1 `for`.

## Dependencies
The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-error` contributes conflicting types for 'a'. `dg-message` contributes note: previous declaration of 'a'" "note. The path `sources/gcc/gcc/testsuite/gcc.dg/redecl-13.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 9 source lines, 370 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-error` marker(s), 1 `dg-message` marker(s).
