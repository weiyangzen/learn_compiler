# Research: sources/gcc/gcc/testsuite/gcc.misc-tests/gcov-7.c

## Purpose
This run-time GCC testsuite case exercises GCC coverage instrumentation and the gcov post-processing expectations encoded in comments and `run-gcov` directives. Check that gcov correctly reports line counts, branch percentages, and call return percentages for functions that call longjmp.

## Important APIs/Data Structures
- Named functions in the file include `bar`, `foo`, `passed`, `leave`, `main`; they are small by design and mostly serve as harness entry points for one regression scenario each.
- `bar` is a small harness helper for this file's regression scenario.
- `foo` is a small harness helper for this file's regression scenario.
- `passed` is a small harness helper for this file's regression scenario.
- `leave` is a small harness helper for this file's regression scenario.

## Control Flow
Labels or computed gotos are present, so the test cares about non-structured edges as much as ordinary branching. `setjmp`/`longjmp` edges are intentionally included because instrumentation around complex edges and returns-twice semantics has regressed before.

## Dependencies
- Headers: `<setjmp.h>`.
- Compiler features under test include `setjmp/longjmp`, `gcov post-processing`.

## Integration Points
- Integrates with the DejaGnu `run-gcov` helper rather than a standalone linker script; the source comments and `dg-final` directives describe the expected coverage artifact shape.

## Risks
- Coverage comments couple the test to source line layout and CFG construction, so even line-number-neutral edits can disturb the expected accounting.

## Test/Build Signals
- `{ dg-do run }`
- `{ dg-options "-fprofile-arcs -ftest-coverage" }`
- `{ dg-final { run-gcov calls branches { -b gcov-7.c } } }`
- Source comments include explicit `count(...)` annotations for gcov execution-count validation.
