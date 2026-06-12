# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/at-property-4.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `at-property-4.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `compile` case, and the source exists to lock down @property declaration syntax, attributes, and semantic checks. The leading file comment frames the intent as: Test that all the new property attributes can be parsed. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (int) myGetter, - (int) myGetterB, - (int) myGetter2.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass.
- Property surface under test: (assign) id property_as_1, (copy) id property_as_2, (retain) id property_as_3, (atomic) int property_at_1, (nonatomic) int property_at_2, (readonly) int property_rw_1, (readwrite) int property_rw_2, (class) int property_cl_1, and 26 more.
- Method signatures that define the ObjC-facing API contract: - (int) myGetter, - (int) myGetterB, - (int) myGetter2, - (void) mySetter: (int)property, - (void) mySetterB: (int)property, - (void) mySetter2: (int)property.
- Key Objective-C++ constructs exercised directly: Objective-C property declarations.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Raw control-flow signals in the source include 5 `if` branch(es).
- Message-dispatch or declaration flow is centered on - (int) myGetter, - (int) myGetterB, - (int) myGetter2, - (void) mySetter: (int)property, - (void) mySetterB: (int)property, - (void) mySetter2: (int)property.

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
- Inline expectation counts: dg-error=18, dg-warning=2.
