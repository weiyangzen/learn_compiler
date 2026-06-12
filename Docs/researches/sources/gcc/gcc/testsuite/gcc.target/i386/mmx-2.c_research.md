# Research: sources/gcc/gcc/testsuite/gcc.target/i386/mmx-2.c

## Purpose
Test that the intrinsics compile without optimization. All of them are defined as inline functions in mmintrin.h that reference the proper builtin functions. Defining away "extern" and "__inline" results in all of them being compiled as proper functions. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/mmx-2.c` is an x86 GCC testsuite intrinsics case.

## Important APIs/Data Structures
- Preprocessor macros: `extern, __inline`.

## Control Flow
There is little explicit runtime sequencing in the source. The meaningful flow is the testsuite pipeline: preprocess, compile under target-specific options, and compare diagnostics or emitted assembly against directives.

## Dependencies
Included headers: `<mmintrin.h>`. Direct compile options: `"-O0 -Werror-implicit-function-declaration -mmmx"`. Named option bundles from the harness: `bind_pic_locally`.

## Integration Points
The file integrates `<immintrin.h>` or sibling vector headers with x86 builtin expansion and final instruction selection in the backend.

## Risks
Code-generation expectations are brittle when combine, reload/LRA, if-conversion, builtin expansion, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O0 -Werror-implicit-function-declaration -mmmx"`.
- `dg-add-options`: `bind_pic_locally`.
- No explicit `dg-final` assertions are embedded; success is compile or run completion under the harness.
