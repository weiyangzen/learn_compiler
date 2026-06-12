# Research: sources/gcc/gcc/testsuite/obj-c++.dg/selector-2.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `selector-2.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down selector literal parsing, typing, and code generation. The leading file comment frames the intent as: Test that we don't ICE when issuing a -Wselector warning. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is -(void) foo.

## Important APIs/data structures
- Objective-C interfaces declared here: Foo.
- Objective-C implementations present in the file: Foo.
- Method signatures that define the ObjC-facing API contract: -(void) foo.
- Key Objective-C++ constructs exercised directly: selector literals.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Message-dispatch or declaration flow is centered on -(void) foo.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -Wselector, -Wno-objc-root-class.
- Header/runtime dependencies named directly in the file: <objc/objc.h>.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -Wselector, -Wno-objc-root-class.
- Inline expectation counts: dg-warning=1.
