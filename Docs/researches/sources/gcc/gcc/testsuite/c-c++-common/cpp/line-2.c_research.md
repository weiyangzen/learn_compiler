# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/line-2.c

## Purpose
This file checks source-location builtins and mapping flags such as `__FILE__`, `#line`, or prefix remapping, where exact strings or line numbers matter. The harness directives request do preprocess, options "-dD -include $srcdir/c-c++-common/cpp/line-2.h -nostdinc", regexp {In file included from <command-line>:\n[^\n]*/line-2.h:4:2: error: #error wrong\n, regexp {[^\n]*/line-2.c:3:11: error: macro 'bill' passed 1 arguments, but takes just 0\n[^\n]*/line-2.h:3:9: note: macro 'bill' defined here\n.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as <command-line>.

## Control Flow
Failure is mostly encoded by deliberately triggering `#error` or `#warning` when the compiler reaches a forbidden branch.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do preprocess, options "-dD -include $srcdir/c-c++-common/cpp/line-2.h -nostdinc", regexp {In file included from <command-line>:\n[^\n]*/line-2.h:4:2: error: #error wrong\n, regexp {[^\n]*/line-2.c:3:11: error: macro 'bill' passed 1 arguments, but takes just 0\n[^\n]*/line-2.h:3:9: note: macro 'bill' defined here\n. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output.
