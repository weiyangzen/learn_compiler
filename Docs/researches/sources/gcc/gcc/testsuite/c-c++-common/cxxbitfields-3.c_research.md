# Research: sources/gcc/gcc/testsuite/c-c++-common/cxxbitfields-3.c

## Purpose
This file covers C++-style bit-field layout or diagnostics from the shared C/C++ testsuite, keeping behavior aligned across both front ends. Top-of-file commentary says: { dg-do compile { target i?86-*-* x86_64-*-* } } { dg-options "-O2 -fno-allow-store-data-races" } Make sure we don't narrow down to a QI or HI to store into VAR.J, but instead use an SI. The harness directives request do compile { target i?86-*-* x86_64-*-*, options "-O2 -fno-allow-store-data-races", final { scan-assembler "movl.*, _?var" { target nonpic, final { scan-assembler "movl.*, (_?var|\\(%)" { target { ! nonpic.

## Important APIs/Data Structures
Declared test entrypoints include setit. Named aggregates used as data fixtures are struct S.

## Control Flow
Executable logic is concentrated in setit, which keeps the source minimal and makes each statement correspond to one expectation.

## Dependencies
It depends on DejaGnu `dg-*` directives for mode selection, option injection, and expected diagnostics.

## Integration Points
This case sits in `c-c++-common`, meaning the same source form is intended to exercise behavior shared between GCC's C-family front ends.

## Risks
These tests are intentionally small, so they are sensitive to wording, exact source locations, and standard-mode defaults rather than broad end-user behavior.

## Test/Build Signals
Primary harness signals are do compile { target i?86-*-* x86_64-*-*, options "-O2 -fno-allow-store-data-races", final { scan-assembler "movl.*, _?var" { target nonpic, final { scan-assembler "movl.*, (_?var|\\(%)" { target { ! nonpic. Because the file is marked `dg-do compile`, successful parsing and semantic analysis are the main pass/fail signal.
