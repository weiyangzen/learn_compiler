# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin_location.c

## Purpose
This file is a small GCC front-end regression test whose source text itself is the specification for the expected compile, preprocess, or runtime behavior. It is tagged to guard regression case(s) c++/66561. Top-of-file commentary says: PR c++/66561 - __builtin_LINE at al. The harness directives request do compile.

## Important APIs/Data Structures
Primary builtins/operators under test are __builtin_LINE, __builtin_FILE, __builtin_FUNCTION, __builtin_constant_p. Named aggregates used as data fixtures are enum E0, enum F, struct S. Key macros defined locally are Assert, CONCAT, CAT. Relevant pragma payloads include GCC diagnostic push, GCC diagnostic ignored "-Waddress", GCC diagnostic pop.

## Control Flow
Conditional preprocessing drives the main decision points through expressions such as __cplusplus >= 201103L, __STDC_VERSION__ >= 201112L, !__cplusplus || __cplusplus >= 201103L. Where the case runs, control flows into runtime assertions or abort paths so a miscompile becomes an execution failure instead of a silent preprocess mismatch.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes.

## Test/Build Signals
Primary harness signals are do compile. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
