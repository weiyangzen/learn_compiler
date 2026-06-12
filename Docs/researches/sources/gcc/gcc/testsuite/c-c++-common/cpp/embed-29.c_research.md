# Research: sources/gcc/gcc/testsuite/c-c++-common/cpp/embed-29.c

## Purpose
This file validates the preprocessor's `#embed` and `__has_embed` implementation, using small fixtures and directive-only compile paths to pin down search, limit, prefix/suffix, and empty-file behavior. It is tagged to guard regression case(s) tree-optimization/118207. Top-of-file commentary says: PR tree-optimization/118207 { dg-do compile } { dg-options "-O2" } The harness directives request do compile, options "-O2".

## Important APIs/Data Structures
Primary builtins/operators under test are #embed. Declared test entrypoints include foo. Named aggregates used as data fixtures are struct A, struct B.

## Control Flow
Executable logic is concentrated in foo, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics. Embed cases additionally rely on external fixture bytes under the configured `--embed-dir`, so file contents and search paths are part of the test contract.

## Integration Points
This case integrates with the C and C++ shared preprocessor testsuite, so one source must remain meaningful across both front ends unless the dg directives narrow the language. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior. It also depends on exact token expansion semantics, making it vulnerable to off-by-one line tracking or remapping changes.

## Test/Build Signals
Primary harness signals are do compile, options "-O2". Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
