# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/counter-3.c

## Purpose
This file tests monotonic expansion behavior for the `__COUNTER__` predefined macro. Top-of-file commentary says: Contributed by Ollie Wild <aaw@google.com>. The harness directives request do preprocess, options "-fdirectives-only -fpreprocessed".

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as <aaw@google.com>, "-fdirectives-only -fpreprocessed".

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes.

## Test/Build Signals
Primary harness signals are do preprocess, options "-fdirectives-only -fpreprocessed". Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output.
