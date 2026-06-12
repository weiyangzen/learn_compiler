# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/at-property-28.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `at-property-28.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `compile` case, and the source exists to lock down @property declaration syntax, attributes, and semantic checks. The leading file comment frames the intent as: Test errors when extending a property in a class extension. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass.
- Property surface under test: (readonly, retain) id property1, (readonly) int property2, (readonly, getter=y) int property3, (readonly) int property4, (readonly) int property5, (readwrite, copy) id property1, (readwrite, nonatomic) int property2, (readwrite, getter=x) int property3, and 2 more.
- Key Objective-C++ constructs exercised directly: Objective-C property declarations.
- External API surface pulled in by `#include`: <objc/objc.h>, <objc/runtime.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Header/runtime dependencies named directly in the file: <objc/objc.h>, <objc/runtime.h>.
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
- Inline expectation counts: dg-warning=4, dg-message=4.
