# Research: sources/gcc/gcc/testsuite/gcc.misc-tests/gcov-15.c

## Purpose
This run-time GCC testsuite case exercises GCC coverage instrumentation and the gcov post-processing expectations encoded in comments and `run-gcov` directives. Test gcov multiple paths to file.

## Important APIs/Data Structures
- Key macros include `RECURSIVE`.
- Named functions in the file include `__attribute__`, `main`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `__attribute__` is a small harness helper for this file's regression scenario.
- `main` is the harness entry point and triggers the compile-time or run-time path that the test wants the GCC testsuite to observe.

## Control Flow
Control flow is intentionally shallow: each helper isolates one condition or call pattern so failures map back to a single compiler behavior.

## Dependencies
- Headers: `"./gcov-15.c"`.
- Compiler features under test include `GCC attributes`, `gcov post-processing`.

## Integration Points
- Integrates with the DejaGnu `run-gcov` helper rather than a standalone linker script; the source comments and `dg-final` directives describe the expected coverage artifact shape.

## Risks
- Coverage comments couple the test to source line layout and CFG construction, so even line-number-neutral edits can disturb the expected accounting.

## Test/Build Signals
- `{ dg-do run }`
- `{ dg-options "-fprofile-arcs -ftest-coverage" }`
- `{ dg-final { run-gcov { -a gcov-15.c } } }`
- Source comments include explicit `count(...)` annotations for gcov execution-count validation.
