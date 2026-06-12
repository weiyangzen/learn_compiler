# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/at-property-29.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `at-property-29.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `compile` case, and the source exists to lock down @property declaration syntax, attributes, and semantic checks. The leading file comment frames the intent as: Test missing '=' in setter/getter attributes. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass.
- Property surface under test: (getter) int property_a, (setter) int property_b, (assign, getter) int property_c, (retain, getter=) id x, (retain, setter=) id y.
- Key Objective-C++ constructs exercised directly: Objective-C property declarations.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Header/runtime dependencies named directly in the file: <objc/objc.h>.
- The testcase lives inside the Objective-C++ property and dot-syntax subtests, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.
- It also plugs into one focused subdirectory family, which means neighboring tests collectively cover the same language feature from parser, semantic, and code-generation angles.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Inline expectation counts: dg-error=5.
