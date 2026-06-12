# Research: sources/gcc/gcc/testsuite/obj-c++.dg/overload-1.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `overload-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down C++ overload resolution in the presence of Objective-C messaging. The leading file comment frames the intent as: Make sure we can overload on ObjC classes. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome.

## Important APIs/data structures
- Supporting language-level data structures and names: C/C++ aggregate/class names A, X.
- Key Objective-C++ constructs exercised directly: C++ class declarations.

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.

## Dependencies
- DejaGNU action is `dg-do compile`.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
