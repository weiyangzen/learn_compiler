# Research: sources/gcc/gcc/testsuite/gcc.dg/fixits.c

## Purpose
This testcase targets `fixits.c` under the `gcc.dg` harness. It belongs to diagnostic fix-it coverage and checks that GCC emits the intended error text plus caret or insertion hints. Verify that we issue a hint for "." used with a ptr to a struct. The primary harness action is compile. It is further shaped by options such as -fdiagnostics-show-caret. The visible entry surface is centered on test_1, test_2, test_3.

## Important APIs/data structures
- Functions or macro-generated entry points: test_1, test_2, test_3.
- Structs declared locally: foo.
- Unions declared locally: u.

## Control flow
Execution or semantic triggering flows through test_1, test_2, test_3. Visible statement flow includes 3 `return`. For negative tests, the effective flow ends at front-end parsing or semantic analysis, where exact diagnostics are the expected outcome.

## Dependencies
The file depends primarily on GCC front-end parsing, fixed-point or attribute semantics, and DejaGnu directive processing rather than project-local libraries.

## Integration points
`dg-do` contributes compile. `dg-options` contributes -fdiagnostics-show-caret. `dg-error` contributes 'ptr' is a pointer; did you mean to use '->'?, request for member 'x' in something not a structure or union. This source integrates with GCC's diagnostic rendering tests, where caret positions and suggested insertions are part of the externally visible contract.

## Risks
The contract includes exact diagnostics, so wording, caret placement, or source-location changes can break the test without a semantic regression. Caret-enabled fix-it tests are especially fragile because formatting details are part of the expected output.

## Test/build signals
Build/test signal summary: 41 source lines, 1031 bytes, 1 `dg-do` markers, 1 `dg-options` markers, 3 `dg-error` markers, diagnostic fix-it coverage.
