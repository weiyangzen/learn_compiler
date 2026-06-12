# Research: sources/gcc/gcc/testsuite/gcc.dg/c99-math.h

## Purpose
- This `c99-math.h` entry is a GCC `gcc.dg` support header test focused on C99 conformance around the constructs exercised in the file.
- The file has no standalone DejaGnu action; its purpose is to supply declarations or macro scaffolding that sibling tests compile or run through.
- It integrates as shared test content for `c99-math-double-1.c`, `c99-math-float-1.c`, `c99-math-long-double-1.c`, so changes here affect multiple sibling cases rather than one isolated compilation.

## Important APIs/Data Structures
- Headers pulled in: `<math.h>, <fenv.h>`.
- Macro surface: `C99_MATH_TESTS`.
- Callable entry points are limited to prototypes `abort`.
- Notable library or builtin-facing calls: `abort, feclearexcept, fpclassify, isfinite, isgreater, isgreaterequal, and 6 more`.

## Control Flow
- There is no meaningful runtime algorithm here; control stays in declaration parsing, initializer checking, macro expansion, or constant-expression folding used to provoke front-end diagnostics.
- When included, the header contributes macro-expanded control fragments rather than standalone execution, so consumers inherit its branches and diagnostic surface.

## Dependencies
- Standard and local include dependencies: `<math.h>, <fenv.h>`.
- Runtime/library dependencies visible in the source are `abort, feclearexcept, fpclassify, isfinite, isgreater, isgreaterequal, and 6 more`.
- Because this header is consumed by peer tests, its true dependency surface includes whichever standard library and DejaGnu settings those consumers bring in.

## Integration Points
- The file integrates indirectly as a support unit and only becomes active when another listed test includes or compiles it.
- Siblings that consume this file are `c99-math-double-1.c, c99-math-float-1.c, c99-math-long-double-1.c`, which makes it part of a small local test cluster rather than a one-off artifact.

## Risks
- Textual inclusion creates coupling: edits to shared headers or included `.c` fragments can shift diagnostics across multiple reports at once.

## Test/Build Signals
- Harness action: none in-file; this is consumed as support content.
- Compiler options: none beyond whatever the including test or default harness supplies.
- Directive counts: no DejaGnu directives present in the file body.
- Known local consumers in this work item: `c99-math-double-1.c, c99-math-float-1.c, c99-math-long-double-1.c`.
