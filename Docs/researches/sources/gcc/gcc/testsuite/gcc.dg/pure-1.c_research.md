# Research: sources/gcc/gcc/testsuite/gcc.dg/pure-1.c

## Purpose
This file is a GCC testsuite C testcase for `pure-1.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Regression test for PR middle-end/23584, Verify that dereferencing a volatile element in a struct causes the function not be pure.. It preserves a narrow historical compiler behavior using inline DejaGnu directives, compact source patterns, and sometimes runtime checks. The visible callable surface centers on func_a. Scenario-shaping options include -O1 -fdump-ipa-pure-const.

## Important APIs/data structures
- Functions declared or defined here: func_a.
- Struct types visible to parsing, layout, debug-info, or optimization checks: test_a.
- File-scope objects and declaration anchors: a.

## Control flow
Execution and compiler pressure flow through func_a. Visible statement structure includes 1 `for`, 1 `return`. Post-compile validation is driven by artifact scans such as found to be pure: func_a.

## Dependencies
Compiler-pass dependencies are selected with options such as -O1 -fdump-ipa-pure-const. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O1 -fdump-ipa-pure-const. `dg-final` appears 1 time(s) to gate execution or validate the final compiler artifact. Checked dump streams or pass outputs include pure-const. Artifact integration is expressed through scan patterns such as found to be pure: func_a. The path `sources/gcc/gcc/testsuite/gcc.dg/pure-1.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
Pattern scans over dumps or assembly are brittle when pass names, dump formatting, or symbol spelling changes. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 15 source lines, 393 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), artifact scan coverage.
