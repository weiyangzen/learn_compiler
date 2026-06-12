# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/file-name-1.c

## Purpose
This file checks source-location builtins and mapping flags such as `__FILE__`, `#line`, or prefix remapping, where exact strings or line numbers matter. Top-of-file commentary says: { dg-do preprocess } { dg-additional-options -Wno-pedantic } The harness directives request do preprocess, additional-options -Wno-pedantic, final { scan-file file-name-1.i "main-1 \"\[^\n]*file-name-1.c\"\n", final { scan-file file-name-1.i "main-2 \"\[^\n]*file-name-1.c\"\n", plus 4 more.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as "inner.h", "subdir/inside.h", "main-1 \", "\n", "main-2 \", plus 4 more.

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes.

## Test/Build Signals
Primary harness signals are do preprocess, additional-options -Wno-pedantic, final { scan-file file-name-1.i "main-1 \"\[^\n]*file-name-1.c\"\n", final { scan-file file-name-1.i "main-2 \"\[^\n]*file-name-1.c\"\n", final { scan-file file-name-1.i "inner-1 \"inner.h\"\n", final { scan-file file-name-1.i "inner-2 \"inner.h\"\n", plus 2 more. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output.
