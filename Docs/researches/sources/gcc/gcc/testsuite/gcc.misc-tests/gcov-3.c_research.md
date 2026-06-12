# Research: sources/gcc/gcc/testsuite/gcc.misc-tests/gcov-3.c

## Purpose
This run-time GCC testsuite case exercises GCC coverage instrumentation and the gcov post-processing expectations encoded in comments and `run-gcov` directives. Test Gcov with computed gotos.

## Important APIs/Data Structures
- Named functions in the file include `doit`, `do1`, `do2`, `main`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `doit` is a small harness helper for this file's regression scenario.
- `do1` is a small harness helper for this file's regression scenario.
- `do2` is a small harness helper for this file's regression scenario.
- `main` is the harness entry point and turns miscompilation or wrong instrumentation into a failing process status.
- Important file-scope state includes `expect_do1`.

## Control Flow
Labels or computed gotos are present, so the test cares about non-structured edges as much as ordinary branching.

## Dependencies
- No external headers are required; the test mostly depends on builtin GCC syntax, target hooks, or forward declarations.
- Harness gating includes target/support checks such as `{ dg-require-effective-target label_values }`.
- Compiler features under test include `labels-as-values`, `gcov post-processing`.

## Integration Points
- Integrates with the DejaGnu `run-gcov` helper rather than a standalone linker script; the source comments and `dg-final` directives describe the expected coverage artifact shape.

## Risks
- Coverage comments couple the test to source line layout and CFG construction, so even line-number-neutral edits can disturb the expected accounting.
- Target gating is nontrivial, so backend feature drift or unsupported runtime combinations may move this test between active, skipped, and xfailed states.

## Test/Build Signals
- `{ dg-do run }`
- `{ dg-options "-fprofile-arcs -ftest-coverage" }`
- `{ dg-final { run-gcov gcov-3.c } }`
- Source comments include explicit `count(...)` annotations for gcov execution-count validation.
