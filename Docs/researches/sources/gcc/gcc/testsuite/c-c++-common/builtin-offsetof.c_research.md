# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-offsetof.c

## Purpose
This file checks GCC builtin semantics, mostly by forcing compile-time diagnostics or constant-expression behavior around front-end builtin handling. It is tagged to guard regression case(s) c++/38699. Top-of-file commentary says: Contributed by Dodji Seketeli <dodji@redhat.com> Origin PR c++/38699 { dg-options "-Warray-bounds" } { dg-do compile } The harness directives request options "-Warray-bounds", do compile, error "non constant address", warning "greater than size", plus 1 more.

## Important APIs/Data Structures
Primary builtins/operators under test are __builtin_offsetof. Declared test entrypoints include f0. Named aggregates used as data fixtures are struct A, struct B.

## Control Flow
Executable logic is concentrated in f0, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends. Diagnostic text fragments such as non constant address, greater than size are integration points with the compiler's wording and location machinery. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions.

## Test/Build Signals
Primary harness signals are options "-Warray-bounds", do compile, error "non constant address", warning "greater than size", error "non constant address". Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Recorded expectation fragments include non constant address, greater than size. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
