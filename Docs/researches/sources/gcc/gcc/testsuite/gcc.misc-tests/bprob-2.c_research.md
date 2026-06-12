# Research: sources/gcc/gcc/testsuite/gcc.misc-tests/bprob-2.c

## Purpose
This testsuite GCC testsuite case acts as a focused runtime or benchmark-style regression in the miscellaneous testsuite bucket. Test profile-directed block ordering with computed gotos.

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
- Compiler features under test include `labels-as-values`.

## Integration Points
- The file plugs into the standard GCC testsuite harness and encodes its acceptance criteria directly in DejaGnu directives and inline annotations.

## Risks
- Target gating is nontrivial, so backend feature drift or unsupported runtime combinations may move this test between active, skipped, and xfailed states.

## Test/Build Signals

