# Research: sources/gcc/gcc/testsuite/obj-c++.dg/protocol-forward-2.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `protocol-forward-2.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down forward declarations of protocols and their later use. The leading file comment frames the intent as: Test that all protocols appearing in @interface declarations are real (ie, we saw a full @protocol definition with list of methods), and not just forward-references (ie, "@protocol NSObject;"). This test checks protocols implemented by other protocols. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (int)method2, - (int)method3, - (int)method4.

## Important APIs/data structures
- Objective-C interfaces declared here: declarations, MyClass, MyClass2, MyClass3, MyClass4, MyClass5, MyClass6, MyClass7, MyClass8.
- Protocol declarations or protocol names referenced in declarations: definition, NSObject, MyProtocol, MyProtocol2, MyProtocol3, MyProtocol4, MyProtocol5, MyProtocol6, MyProtocol7, MyProtocol8.
- Method signatures that define the ObjC-facing API contract: - (int)method2, - (int)method3, - (int)method4, - (int)method5, - (int)method6, - (int)method7, - (int)method, - (int)method8.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Message-dispatch or declaration flow is centered on - (int)method2, - (int)method3, - (int)method4, - (int)method5, - (int)method6, - (int)method7, and 2 more.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Header/runtime dependencies named directly in the file: <objc/objc.h>.
- The testcase lives inside the Objective-C++ protocol coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Inline expectation counts: dg-warning=5.
