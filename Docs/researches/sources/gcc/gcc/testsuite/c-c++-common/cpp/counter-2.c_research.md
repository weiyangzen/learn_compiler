# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/counter-2.c

## Purpose
This file tests monotonic expansion behavior for the `__COUNTER__` predefined macro. Top-of-file commentary says: Contributed by Ollie Wild <aaw@google.com>. The harness directives request do preprocess, options -fdirectives-only, error "'__COUNTER__' expanded inside directive with '-fdirectives-only'".

## Important APIs/Data Structures
The file is mostly declarative; the important fixtures are literal inputs such as <aaw@google.com>.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as __COUNTER__  /* Macro not expanded. */, __COUNTER__ == 0  /* { dg-error "'__COUNTER__' expanded inside directive with '-fdirectives-only'" } */.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as '__COUNTER__' expanded inside directive with '-fdirectives-only' are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes.

## Test/Build Signals
Primary harness signals are do preprocess, options -fdirectives-only, error "'__COUNTER__' expanded inside directive with '-fdirectives-only'". Because the file is marked for preprocessing, the build signal is emitted before code generation and mostly lives in diagnostics or preprocessed output. Recorded expectation fragments include '__COUNTER__' expanded inside directive with '-fdirectives-only'.
