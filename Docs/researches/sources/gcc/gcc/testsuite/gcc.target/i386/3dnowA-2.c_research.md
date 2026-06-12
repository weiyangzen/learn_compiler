# Research: sources/gcc/gcc/testsuite/gcc.target/i386/3dnowA-2.c

## Purpose
Test that the intrinsics compile without optimization. All of them are defined as inline functions in mmintrin.h that reference the proper builtin functions. Defining away "extern" and "__inline" results in all of them being compiled as proper functions. In practice, `sources/gcc/gcc/testsuite/gcc.target/i386/3dnowA-2.c` is a codegen GCC testsuite case for the i386 target.

## Important APIs/Data Structures
- Preprocessor macros that generate test surface area: `extern, __inline`.

## Control Flow
Most of the interesting flow is macro-generated. GCC expands the templates into many similarly structured helpers, and the testsuite inspects the resulting assembly, diagnostics, or optimizer choices.

## Dependencies
Included headers or sibling sources: `<mm3dnow.h>`. Direct `dg-options`: `"-O0 -Werror-implicit-function-declaration -march=k8 -m3dnow"`. Additional test harness options: `bind_pic_locally`. Effective-target prerequisites: `3dnow`.

## Integration Points
The main integration point is the i386/x86 backend, especially x87, 3DNow!, inline asm constraints, and old regression behavior.

## Risks
Instruction-selection regressions can be masked by successful compilation if combine, reload, scheduling, or builtin expansion starts choosing a different but still legal-looking sequence.

## Test/Build Signals
- `dg-do`: `assemble`.
- `dg-options`: `"-O0 -Werror-implicit-function-declaration -march=k8 -m3dnow"`.
- `dg-add-options`: `bind_pic_locally`.
- `dg-require-effective-target`: `3dnow`.
- No `dg-final` directives are present; the success signal is a clean compile, assemble, or run according to `dg-do`.
