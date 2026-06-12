# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/line-4.c

## Purpose
This file checks source-location builtins and mapping flags such as `__FILE__`, `#line`, or prefix remapping, where exact strings or line numbers matter. The harness directives request do preprocess, options "-dD -include $srcdir/c-c++-common/cpp/line-4.h -nostdinc", final { scan-file line-4.i {# 0 "[^\n]*/line-4.c"\n# 0 "<built-in>"\n, final { scan-file line-4.i {# 0 "<command-line>"\n# 1 "[^\n]*/line-4.h" 1\n#define bob 1\n, plus 1 more.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "[^\n]*/line-4.c", "<built-in>, "<command-line>, "\n# 1 ", " 2\n# 1 ".

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do preprocess, options "-dD -include $srcdir/c-c++-common/cpp/line-4.h -nostdinc", final { scan-file line-4.i {# 0 "[^\n]*/line-4.c"\n# 0 "<built-in>"\n, final { scan-file line-4.i {# 0 "<command-line>"\n# 1 "[^\n]*/line-4.h" 1\n#define bob 1\n, final { scan-file line-4.i {#define bill\(\) 2\n# 0 "<command-line>" 2\n# 1 "[^\n]*/line-4.c"\nint line1;\n. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output.
