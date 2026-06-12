# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/fmacro-prefix-map.c

## Purpose
This file checks source-location builtins and mapping flags such as `__FILE__`, `#line`, or prefix remapping, where exact strings or line numbers matter. Top-of-file commentary says: { dg-do compile } { dg-options "-fmacro-prefix-map==MACRO-PREFIX" } The harness directives request do compile, options "-fmacro-prefix-map==MACRO-PREFIX", message "FILE starts with MACRO-PREFIX", message "BASE_FILE starts with MACRO-PREFIX".

## Important APIs/Data Structures
Relevant pragma payloads include message "FILE starts with " __FILE__       /* { dg-message "FILE starts with MACRO-PREFIX" } */, message "BASE_FILE starts with " __BASE_FILE__  /* { dg-message "BASE_FILE starts with MACRO-PREFIX" } */.

## Control Flow
The file has almost no algorithmic flow; GCC's parser or preprocessor reads the source linearly and the dg annotations describe which line must succeed, warn, or fail.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. Diagnostic text fragments such as FILE starts with MACRO-PREFIX, BASE_FILE starts with MACRO-PREFIX are integration points with the compiler's wording and location machinery.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. Expected diagnostics match substrings, so refactoring message text or moving the primary location can cause spurious regressions. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes.

## Test/Build Signals
Primary harness signals are do compile, options "-fmacro-prefix-map==MACRO-PREFIX", message "FILE starts with MACRO-PREFIX", message "BASE_FILE starts with MACRO-PREFIX". Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Recorded expectation fragments include FILE starts with MACRO-PREFIX, BASE_FILE starts with MACRO-PREFIX.
