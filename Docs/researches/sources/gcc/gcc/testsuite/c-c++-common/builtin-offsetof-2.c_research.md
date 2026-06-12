# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-offsetof-2.c

## Purpose
This file checks GCC builtin semantics, mostly by forcing compile-time diagnostics or constant-expression behavior around front-end builtin handling. Top-of-file commentary says: { dg-options "-Warray-bounds" } { dg-do compile } Test case exercising pr c/67882 - surprising offsetof result on an invalid array member without diagnostic. The harness directives request options "-Warray-bounds", do compile, warning "index", warning "index", plus 29 more.

## Important APIs/Data Structures
Primary builtins/operators under test are __builtin_offsetof. Declared test entrypoints include test. Named aggregates used as data fixtures are struct A1, struct A1_x_2, struct A1_1_x, struct Ax_2_3, struct A1_1, struct B, struct C, struct FA0, plus 3 more.

## Control Flow
Executable logic is concentrated in test, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends. Diagnostic text fragments such as index are integration points with the compiler's wording and location machinery. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are options "-Warray-bounds", do compile, warning "index", warning "index", warning "index", warning "index", plus 27 more. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Recorded expectation fragments include index.
