# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/dotsyntax-22.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `dotsyntax-22.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C 2 dot-syntax parsing, lookup, and runtime behavior. The leading file comment frames the intent as: PR objc/47784. This testcase used to crash the compiler. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome. The main callable surface visible in this file is example.

## Important APIs/data structures
- Objective-C interfaces declared here: MyClass.
- Property surface under test: (assign,readwrite) SomeType position.
- C/C++ function entry points or helpers: example.
- Supporting language-level data structures and names: typedef aliases x.
- Key Objective-C++ constructs exercised directly: Objective-C property declarations.

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.
- Named C/C++ helpers participating in the flow are example.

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
