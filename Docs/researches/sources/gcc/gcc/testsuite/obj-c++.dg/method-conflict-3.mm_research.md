# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-conflict-3.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `method-conflict-3.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down conflicts between Objective-C selector naming and C++ method or overload lookup. The leading file comment frames the intent as: Test that the compiler can correctly compare protocols in types of method signatures. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (void) method1: (id)x, - (void) method2: (id <A>)x, - (void) method3: (id <A, B>)x.

## Important APIs/data structures
- Objective-C interfaces declared here: MyClass.
- Protocol declarations or protocol names referenced in declarations: A.
- Method signatures that define the ObjC-facing API contract: - (void) method1: (id)x, - (void) method2: (id <A>)x, - (void) method3: (id <A, B>)x, - (void) method4: (id <A, B>)x, - (void) method4: (id <A, B, B>)x, - (void) method5: (id <A, A, B>)x, - (void) method5: (id <A, B, B>)x, - (void) method6: (id <A, A, B, B, C, C>)x, and 22 more.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Message-dispatch or declaration flow is centered on - (void) method1: (id)x, - (void) method2: (id <A>)x, - (void) method3: (id <A, B>)x, - (void) method4: (id <A, B>)x, - (void) method4: (id <A, B, B>)x, - (void) method5: (id <A, A, B>)x, and 24 more.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Header/runtime dependencies named directly in the file: <objc/objc.h>.
- The testcase lives inside the Objective-C++ method/selector coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Inline expectation counts: dg-error=10, dg-message=10.
