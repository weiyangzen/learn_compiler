# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/dir-only-2.c

## Purpose
This file targets `-fdirectives-only` preprocessing, stressing whether GCC can preserve directive semantics while skipping full macro-expanded tokenization. Top-of-file commentary says: Contributed by Ollie Wild <aaw@google.com>. The harness directives request do preprocess, options "-fpreprocessed -fdirectives-only -DNOT_SET".

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as <aaw@google.com>.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as NOT_SET. Failure is mostly encoded by deliberately triggering `#error` or `#warning` when the compiler reaches a forbidden branch.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do preprocess, options "-fpreprocessed -fdirectives-only -DNOT_SET". Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output.
