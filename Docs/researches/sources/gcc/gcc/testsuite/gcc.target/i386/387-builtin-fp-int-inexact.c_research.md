# Research: sources/gcc/gcc/testsuite/gcc.target/i386/387-builtin-fp-int-inexact.c

## Purpose
Test -fno-fp-int-builtin-inexact for 387. In practice, `sources/gcc/gcc/testsuite/gcc.target/i386/387-builtin-fp-int-inexact.c` is a wrapper GCC testsuite case for the i386 target.

## Important APIs/Data Structures
- Local test companions included directly: `"../../gcc.dg/torture/builtin-fp-int-inexact.c"`.

## Control Flow
The file's own flow is intentionally thin: it includes `../../gcc.dg/torture/builtin-fp-int-inexact.c` and either forwards control into the companion's `main`/helpers or contributes just enough harness code to execute the shared logic. The real sequence of operations therefore lives in the included sibling, while this wrapper controls the mode (`run` vs `compile`).

## Dependencies
Included headers or sibling sources: `"../../gcc.dg/torture/builtin-fp-int-inexact.c"`. Direct `dg-options`: `"-O2 -mfancy-math-387 -mfpmath=387 -fno-fp-int-builtin-inexact"`. Effective-target prerequisites: `fenv_exceptions`.

## Integration Points
The main integration point is the i386/x86 backend, especially x87, 3DNow!, inline asm constraints, and old regression behavior. The wrapper also integrates with a sibling `.c` file that holds the shared implementation under test.

## Risks
Wrapper files can hide drift if the included companion changes semantics while this harness remains trivially green.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-O2 -mfancy-math-387 -mfpmath=387 -fno-fp-int-builtin-inexact"`.
- `dg-require-effective-target`: `fenv_exceptions`.
- No `dg-final` directives are present; the success signal is a clean compile, assemble, or run according to `dg-do`.
