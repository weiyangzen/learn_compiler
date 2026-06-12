# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-large.h

## Purpose
Common tests for prefixed instructions testing whether we can generate a 34-bit offset using 1 instruction. This file is one typed instantiation of the shared large-offset prefixed-address template.

## Important APIs/Data Structures
Defined functions: add, value, set. Preprocessor controls include TYPE, DO_ADD, DO_VALUE, DO_SET, CONSTANT.

## Control Flow
Control flow is organized around helper routine(s) add, value, set; for compile-only tests the harness mainly observes whether GCC lowers those routines as intended.

## Dependencies
Harness dependencies: No explicit DejaGNU directives parsed from the file-local comments..

## Integration Points
This header integrates into the listed test slice by being included from sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-large-dd.c, sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-large-df.c, sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-large-di.c, sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-large-hi.c, sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-large-kf.c, sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-large-qi.c, sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-large-sd.c, sources/gcc/gcc/testsuite/gcc.target/powerpc/prefix-large-sf.c, and 6 more.

## Risks
The main risk is narrow backend coupling: the file locks in one regression shape, so feature gating or lowering changes may require coordinated test updates.

## Test/Build Signals
Build/test signals come from these directives: No explicit DejaGNU directives parsed from the file-local comments.. Passing means compilation or linking succeeds under the encoded target constraints and all final scan assertions match the produced output.

