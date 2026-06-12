# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/dir-only-4.c

## Purpose
This file targets `-fdirectives-only` preprocessing, stressing whether GCC can preserve directive semantics while skipping full macro-expanded tokenization. Top-of-file commentary says: Contributed by Ollie Wild <aaw@google.com>. The harness directives request do preprocess, options "-fdirectives-only -Wunused-macros", error "'-fdirectives-only' is incompatible with '-Wunused-macros'\n" "'-Wunused-macros' check" { target *-*-*.

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as <aaw@google.com>, "-fdirectives-only -Wunused-macros", " ".

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as '-fdirectives-only' is incompatible with '-Wunused-macros'\n are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do preprocess, options "-fdirectives-only -Wunused-macros", error "'-fdirectives-only' is incompatible with '-Wunused-macros'\n" "'-Wunused-macros' check" { target *-*-*. Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include '-fdirectives-only' is incompatible with '-Wunused-macros'\n.
