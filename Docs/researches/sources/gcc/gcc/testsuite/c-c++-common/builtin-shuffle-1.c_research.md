# Research: sources/gcc/gcc/testsuite/c-c++-common/builtin-shuffle-1.c

## Purpose
This file checks GCC builtin semantics, mostly by forcing compile-time diagnostics or constant-expression behavior around front-end builtin handling. It is tagged to guard regression case(s) c++/78089. Top-of-file commentary says: PR c++/78089 { dg-do run } { dg-additional-options "-fno-common" { target hppa*-*-hpux* } } The harness directives request do run, additional-options "-fno-common" { target hppa*-*-hpux*.

## Important APIs/Data Structures
Primary builtins/operators under test are __builtin_shuffle, __builtin_abort. Declared test entrypoints include foo, main. Attribute spellings present in the source include vector_size (4 * __SIZEOF_INT__.

## Control Flow
Where the case runs, control flows into runtime assertions or abort paths so a miscompile becomes an execution failure instead of a silent preprocess mismatch. Executable logic is concentrated in foo, main, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends. The source is coupled directly to builtin recognition in the parser or preprocessor, so any rename, gating change, or standard-mode tweak can flip the outcome.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do run, additional-options "-fno-common" { target hppa*-*-hpux*. Because the file is marked `dg-do run`, both compilation and runtime behavior are part of the expected signal. Its continued presence in the testsuite is itself a regression signal that the original bug stays fixed.
