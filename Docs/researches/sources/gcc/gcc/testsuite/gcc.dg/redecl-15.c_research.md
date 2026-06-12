# Research: sources/gcc/gcc/testsuite/gcc.dg/redecl-15.c

## Purpose
This file is a GCC testsuite C testcase for `redecl-15.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Test for ICE with redeclaration in inner scope which is accepted despite incompatible type., Origin: Joseph Myers <joseph@codesourcery.com>. It targets language diagnostics and type rules, using compact declarations to lock down exactly when GCC warns, rejects, or accepts borderline constructs. The visible callable surface centers on f, g. Scenario-shaping options include -std=gnu89.

## Important APIs/data structures
- Functions declared or defined here: f, g.

## Control flow
Execution and compiler pressure flow through f, g. Visible statement structure includes 2 `for`.

## Dependencies
Compiler-pass dependencies are selected with options such as -std=gnu89. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -std=gnu89. `dg-warning` contributes conflicting types for 'g'. `dg-message` contributes note: previous implicit declaration of 'g'. The path `sources/gcc/gcc/testsuite/gcc.dg/redecl-15.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 14 source lines, 376 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-warning` marker(s), 1 `dg-message` marker(s).
