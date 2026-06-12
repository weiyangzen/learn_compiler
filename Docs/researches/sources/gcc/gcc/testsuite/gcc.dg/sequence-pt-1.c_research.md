# Research: sources/gcc/gcc/testsuite/gcc.dg/sequence-pt-1.c

## Purpose
This file is a GCC testsuite C testcase for `sequence-pt-1.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Test for sequence point warnings., Origin: Michael Meeks in <URL:http://gcc.gnu.org/ml/gcc-patches/1998-06/msg00316.html>, adapted to a testcase by Joseph Myers <jsm28@cam.ac.uk>.. It preserves a narrow historical compiler behavior using inline DejaGnu directives, compact source patterns, and sometimes runtime checks. The visible callable surface centers on fn, fnb, fnc, sprintf, foo. Scenario-shaping options include -Wsequence-point.

## Important APIs/data structures
- Functions declared or defined here: fn, fnb, fnc, sprintf, foo.
- `extern` contracts or harness hooks: fn, fnb, fnc, sprintf.
- Struct types visible to parsing, layout, debug-info, or optimization checks: s.
- Typedef aliases used to pin front-end or ABI interpretation: uintptr_t.

## Control flow
Execution and compiler pressure flow through fn, fnb, fnc, sprintf, foo. Visible statement structure includes 1 `for`.

## Dependencies
The testcase expects harness or libc-provided definitions for fn, fnb, fnc, sprintf. Compiler-pass dependencies are selected with options such as -Wsequence-point. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -Wsequence-point. `dg-warning` contributes undefined" "sequence point warning. `dg-bogus` contributes undefined" "bogus sequence point warning. The path `sources/gcc/gcc/testsuite/gcc.dg/sequence-pt-1.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
The contract depends on exact diagnostics, so wording, caret placement, or the chosen emission point can break the testcase without a semantic regression. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 109 source lines, 5905 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 40 `dg-warning` marker(s), 17 `dg-bogus` marker(s).
