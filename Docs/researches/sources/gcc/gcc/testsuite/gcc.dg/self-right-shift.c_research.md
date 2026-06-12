# Research: sources/gcc/gcc/testsuite/gcc.dg/self-right-shift.c

## Purpose
This file is a GCC testsuite C testcase for `self-right-shift.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Self right-shift should be optimized to 0.. It preserves a narrow historical compiler behavior using inline DejaGnu directives, compact source patterns, and sometimes runtime checks. The visible callable surface centers on foo. Scenario-shaping options include -O2 -fdump-tree-optimized.

## Important APIs/data structures
- Functions declared or defined here: foo.

## Control flow
Execution and compiler pressure flow through foo. Visible statement structure includes 2 `return`. Post-compile validation is driven by artifact scans such as return 0;.

## Dependencies
Compiler-pass dependencies are selected with options such as -O2 -fdump-tree-optimized. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -O2 -fdump-tree-optimized. `dg-final` appears 1 time(s) to gate execution or validate the final compiler artifact. Checked dump streams or pass outputs include optimized. Artifact integration is expressed through scan patterns such as return 0;. The path `sources/gcc/gcc/testsuite/gcc.dg/self-right-shift.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
Pattern scans over dumps or assembly are brittle when pass names, dump formatting, or symbol spelling changes. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 12 source lines, 224 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-final` marker(s), artifact scan coverage.
