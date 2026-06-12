# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/at-property-15.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `at-property-15.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `compile` case, and the source exists to lock down baseline Objective-C property parsing and semantics. The leading file comment frames the intent as: Test that -Wno-property-assign-default turns off all "object property xxx has no assign, return or copy attribute" warnings. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass.
- Property surface under test: id property_a, (readonly) id property_b, id *property_c, Class property_d, MyRootClass *property_e.
- Key Objective-C++ constructs exercised directly: Objective-C property declarations.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -Wno-property-assign-default.
- Header/runtime dependencies named directly in the file: <objc/objc.h>.
- The testcase lives inside the Objective-C++ property and dot-syntax subtests, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- It also plugs into one focused subdirectory family, which means neighboring tests collectively cover the same language feature from parser, semantic, and code-generation angles.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -Wno-property-assign-default.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
