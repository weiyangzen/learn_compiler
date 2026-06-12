# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/c23-ucn-2.c

## Purpose
Test characters not permitted in UCNs in C17: -std=c23 -Wc11-c23-compat.

## Important APIs/Data Structures
- The main observable API is the DejaGnu directive set embedded in comments plus raw preprocessing tokens in this .c translation unit.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Conditional compilation is central to the scenario, with directive counts: if=329, endif=329.
- Expected diagnostics are asserted inline, coupling control flow to exact parser/preprocessor branches that emit warning=630, error=10.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -std=c23 -Wc11-c23-compat.

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.

## Risks
- The test is brittle with respect to diagnostic wording and category boundaries because it matches inline messages such as warning: "is not a valid universal character"; warning: "is not a valid universal character"; warning: "is not a valid universal character"; warning: "is not a valid universal character".

## Test/Build Signals
- File kind: .c translation unit; line count: 996.
- Harness mode: compile.
- Build flags: -std=c23 -Wc11-c23-compat.
- Inline expected diagnostics: warning=630, error=10.
