# Research: sources/gcc/gcc/testsuite/gcc.dg/cpp/pragma-once-1.c

## Purpose
PR preprocessor/15167 Origin: Roland Meub <Roland.Meub@Tenovis.com>.

## Important APIs/Data Structures
- The main observable API is the DejaGnu directive set embedded in comments plus raw preprocessing tokens in this .c translation unit.

## Control Flow
- The test harness drives the file in `compile` mode, so success is determined at the preprocessing/compilation/runtime stage selected by `dg-do`.
- Execution is mostly delegated to the included companion file; this wrapper only sets language mode or target requirements before handing control to shared test logic.

## Dependencies
- Primary external dependency: GCC DejaGnu comment directives such as `dg-do`, `dg-options`, and diagnostic matchers parsed by the testsuite harness.
- Language mode and flags requested here: -I..
- Textual dependencies referenced by this file: #include "inc/pragma-once-1a.h"; #include "pragma-once-1d.h".

## Integration Points
- This artifact integrates into `gcc.dg/cpp` as a narrow regression test for libcpp behavior rather than general front-end semantics; the source path itself determines where the harness runs it.
- It also integrates with sibling fixtures through include/import edges, so changes to those companion files can change this test without editing the wrapper itself.

## Risks
- The test is sensitive to subtle tokenization and include-state changes even without explicit message matching, so regressions may show up as unexpected success/failure rather than clear wording deltas.
- Because this is a thin wrapper, failures often originate in the shared included file or command-line mode rather than in the wrapper body itself.
- Once-only include optimization is easy to regress because correctness depends on path canonicalization and repeated-include bookkeeping, not just the visible tokens.

## Test/Build Signals
- File kind: .c translation unit; line count: 8.
- Harness mode: compile.
- Build flags: -I..
- Inline expected diagnostics: none recorded in comments; success is inferred from clean processing or from the parent test that consumes this fixture.
- Direct include/import count: 2.
