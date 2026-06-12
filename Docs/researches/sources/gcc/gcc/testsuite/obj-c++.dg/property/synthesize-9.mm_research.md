# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/synthesize-9.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `synthesize-9.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `compile` case, and the source exists to lock down @synthesize-backed property generation and ivar/type matching. The leading file comment frames the intent as: Test that when using @synthesize with a readonly property, the instance variable can be a specialization of the property type. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (void)aMethod.

## Important APIs/data structures
- Objective-C interfaces declared here: ClassA, ClassB, Test, Test2.
- Objective-C implementations present in the file: Test, Test2.
- Protocol declarations or protocol names referenced in declarations: MyProtocol.
- Property surface under test: (assign, readonly) int v, (assign, readonly) float w, (assign, readonly) id x, (assign, readonly) Test *y, (assign, readonly) id <MyProtocol> *z, (assign, readonly) ClassA *a, (assign, readonly) ClassB *b, (assign, readonly) float v, and 6 more.
- Method signatures that define the ObjC-facing API contract: - (void)aMethod.
- Key Objective-C++ constructs exercised directly: Objective-C property declarations, property synthesis, protocol declarations or qualifiers.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Message-dispatch or declaration flow is centered on - (void)aMethod.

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
- Inline expectation counts: dg-error=5, dg-message=5.
