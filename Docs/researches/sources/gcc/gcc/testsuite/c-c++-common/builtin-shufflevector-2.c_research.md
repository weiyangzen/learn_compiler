# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-shufflevector-2.c

## Purpose
This file checks GCC builtin semantics, mostly by forcing compile-time diagnostics or constant-expression behavior around front-end builtin handling. Top-of-file commentary says: { dg-do compile } The harness directives request do compile, error "must be vectors", error "power of two", error "invalid", plus 3 more.

## Important APIs/Data Structures
Primary builtins/operators under test are __builtin_shufflevector. Declared test entrypoints include foo. Attribute spellings present in the source include vector_size(4 * sizeof (long, vector_size(4 * sizeof (int, vector_size(8 * sizeof (int.

## Control Flow
Executable logic is concentrated in foo, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends. Diagnostic text fragments such as must be vectors, power of two, invalid, same element type are integration points with the compiler's wording and location machinery. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are do compile, error "must be vectors", error "power of two", error "invalid", error "invalid", error "same element type", plus 1 more. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Recorded expectation fragments include must be vectors, power of two, invalid, same element type.
