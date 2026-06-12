# Research: sources/gcc/gcc/testsuite/c-c++-common/builtins.c

## Purpose
This file checks GCC builtin semantics, mostly by forcing compile-time diagnostics or constant-expression behavior around front-end builtin handling. Top-of-file commentary says: Test to verify that calls to common built-in functions declared with no prototype do not cause an ICE. The harness directives request do compile, options "-O2 -Wall -Wextra", additional-options "-std=gnu17 -fpermissive" { target c, prune-output "warning".

## Important APIs/Data Structures
Declared test entrypoints include __typeof__. Key macros defined locally are NO_PROTO, CONCAT, UNIQ_NAME, TEST_FUNC, T1, T2, T3.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as __cplusplus. Executable logic is concentrated in __typeof__, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes.

## Test/Build Signals
Primary harness signals are do compile, options "-O2 -Wall -Wextra", additional-options "-std=gnu17 -fpermissive" { target c, prune-output "warning". Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal.
