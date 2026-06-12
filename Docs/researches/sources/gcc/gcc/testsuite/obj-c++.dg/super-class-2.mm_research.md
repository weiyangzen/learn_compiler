# Research: sources/gcc/gcc/testsuite/obj-c++.dg/super-class-2.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `super-class-2.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down superclass lookup and `super` messaging semantics. The leading file comment frames the intent as: Bail out gracefully if attempting to derive from a class that has only been forward-declared (via @class). Conversely, @compatibility_alias declarations should be traversed to find the @interface. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (id) meth1, - (id) meth2.

## Important APIs/data structures
- Objective-C interfaces declared here: FunnyModule, MyProjWpModule, AnotherModule.
- Protocol declarations or protocol names referenced in declarations: MySelTarget, Img.
- Method signatures that define the ObjC-facing API contract: - (id) meth1, - (id) meth2.
- Supporting language-level data structures and names: C/C++ aggregate/class names MyWpModule.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers, compatibility aliases, C++ class declarations.
- External API surface pulled in by `#include`: "../objc-obj-c++-shared/TestsuiteObject.h".

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Message-dispatch or declaration flow is centered on - (id) meth1, - (id) meth2.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Header/runtime dependencies named directly in the file: "../objc-obj-c++-shared/TestsuiteObject.h".
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Inline expectation counts: dg-error=2.
