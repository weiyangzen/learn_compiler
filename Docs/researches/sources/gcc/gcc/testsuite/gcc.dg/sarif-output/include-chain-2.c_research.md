# Research: sources/gcc/gcc/testsuite/gcc.dg/sarif-output/include-chain-2.c

## Purpose
This file is a GCC testsuite C testcase for `include-chain-2.c`. It is exercised through DejaGnu as a `compile` testcase and keeps its expected behavior close to the source via directives or assertions. The stated source-level intent is: Verify that SARIF output can capture chains of include files in diagnostic paths within result locations. Generate an analyzer warning with a path, using a chain of header files both for the warning and for the events within its esxecution path. In textual form, we'd expect something like: In file included from PATH/include-chain-2.c:28: PATH/include-chain-2.h: In function 'test': PATH/include-chain-2.h:6:3: warning: double-'free' of 'ptr' [CWE-415] [-Wanalyzer-double-free] 6 | __builtin_free (ptr); | ^~~~~~~~~~~~~~~~~~~~ 'test': events 1-2 5 | __builtin_free (ptr); | ^~~~~~~~~~~~~~~~~~~~ | | | (1) first 'free' here 6 | __builtin_free (ptr); | ~~~~~~~~~~~~~~~~~~~~ | | | (2) second 'free' here; first 'free' was at (1). It drives a diagnostic scenario whose output is consumed as SARIF, so source spelling, include chains, and caret locations must remain stable enough for structured report validation. Scenario-shaping options include -fanalyzer -fdiagnostics-format=sarif-file.

## Important APIs/data structures
- GCC builtins referenced directly: __builtin_free.

## Control flow
There is little callable surface; the file mainly triggers parser, diagnostics, or dump checks through declarations and directives. Visible statement structure includes 2 `for`.

## Dependencies
Direct header dependencies: "include-chain-2.h". Builtin semantic dependencies: __builtin_free. Compiler-pass dependencies are selected with options such as -fanalyzer -fdiagnostics-format=sarif-file. The file is otherwise self-contained and depends mainly on GCC plus DejaGnu directive processing.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fanalyzer -fdiagnostics-format=sarif-file. `dg-require-effective-target` contributes analyzer. `dg-final` appears 2 time(s) to gate execution or validate the final compiler artifact. The path `sources/gcc/gcc/testsuite/gcc.dg/sarif-output/include-chain-2.c` is integrated through the standard `gcc.dg` DejaGnu harness.

## Risks
Target or environment gating shows architecture, runtime, or debug-format sensitivity. Builtin folding and front-end special cases are part of the contract, making the file sensitive to expansion and optimization changes. The main risk is narrow regression drift in the exact historical behavior the testcase was written to pin down.

## Test/build signals
Build/test signal summary: 35 source lines, 1272 bytes, 1 `dg-do` marker(s), 1 `dg-options` marker(s), 1 `dg-require-effective-target` marker(s), 2 `dg-final` marker(s), header coverage, builtin coverage.
