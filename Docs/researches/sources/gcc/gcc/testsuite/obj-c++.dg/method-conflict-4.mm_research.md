# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-conflict-4.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `method-conflict-4.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down conflicts between Objective-C selector naming and C++ method or overload lookup. The leading file comment frames the intent as: Test that the compiler can correctly compare protocols in types of method signatures. In this test we look at protocols implementing other protocols. The fact that one protocol implements another one doesn't mean that they are identical. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (void) doSomething, - (void) doSomethingElse, - (void) doYetSomethingElse.

## Important APIs/data structures
- Objective-C interfaces declared here: MyClass2.
- Protocol declarations or protocol names referenced in declarations: A, B, C.
- Method signatures that define the ObjC-facing API contract: - (void) doSomething, - (void) doSomethingElse, - (void) doYetSomethingElse, - (void) aMethod: (id <A>)x, - (void) aMethod: (id <B>)x, - (void) bMethod: (id <B>)x, - (void) bMethod: (id <A>)x, - (void) cMethod: (id <A, B>)x, and 11 more.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Message-dispatch or declaration flow is centered on - (void) doSomething, - (void) doSomethingElse, - (void) doYetSomethingElse, - (void) aMethod: (id <A>)x, - (void) aMethod: (id <B>)x, - (void) bMethod: (id <B>)x, and 13 more.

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
- Inline expectation counts: dg-error=6, dg-message=6.
