# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/cxx-property-2.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `cxx-property-2.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `compile` case, and the source exists to lock down property behavior when mixed with C++ language features. The leading file comment frames the intent as: All these C++ keywords are acceptable in ObjC method names, hence should be accepted for property getters and setters. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome.

## Important APIs/data structures
- Objective-C interfaces declared here: Test.
- Property surface under test: (getter=namespace) int p0, (setter=namespace:) int p1, (getter=and) int p2, (setter=and:) int p3, (getter=class) int p4, (setter=class:) int p5, (getter=new) int p6, (setter=new:) int p7, and 4 more.
- Key Objective-C++ constructs exercised directly: Objective-C property declarations.

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.

## Dependencies
- DejaGNU action is `dg-do compile`.
- The testcase lives inside the Objective-C++ property and dot-syntax subtests, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- It also plugs into one focused subdirectory family, which means neighboring tests collectively cover the same language feature from parser, semantic, and code-generation angles.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
