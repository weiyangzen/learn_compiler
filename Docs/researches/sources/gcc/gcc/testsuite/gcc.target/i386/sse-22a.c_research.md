# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse-22a.c

## Purpose
This file is a thin wrapper variant of `sse-22.c`. Its only substantive change is defining `DIFFERENT_PRAGMAS` before inclusion so the underlying intrinsic-compilation matrix is exercised with per-header `#pragma GCC target` switches instead of one aggregate target pragma.

## Important APIs/Data Structures
- Headers: `sse-22.c`.
- Preprocessor helpers/macros: `DIFFERENT_PRAGMAS`.

## Control Flow
- There is almost no local control flow: preprocessing configures the compilation environment, then the included source contributes the real test body.

## Dependencies
- Primary compiler options: `-O0 -Werror-implicit-function-declaration -march=k8`.
- Additional testsuite options: `bind_pic_locally`.

## Integration Points
- This file reuses `sse-22.c` as its implementation body, so behavior is shared with that sibling source and differentiated only by local preprocessor directives or options.

## Risks
- This wrapper contributes almost no independent logic, so failures often originate in the included sibling file or in the altered compiler options rather than in the wrapper itself.

## Test/Build Signals
- Mode: `compile`.
- Key compile flags: `-O0 -Werror-implicit-function-declaration -march=k8`.
