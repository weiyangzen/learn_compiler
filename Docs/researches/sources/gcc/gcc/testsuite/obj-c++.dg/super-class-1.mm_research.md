# Research: sources/gcc/gcc/testsuite/obj-c++.dg/super-class-1.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `super-class-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down superclass lookup and `super` messaging semantics. The leading file comment frames the intent as: Test calling super from within a category method. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is + (int) test_func.

## Important APIs/data structures
- Objective-C interfaces declared here: NSObject, NSMenuItem.
- Objective-C implementations present in the file: NSObject, NSMenuItem.
- Method signatures that define the ObjC-facing API contract: + (int) test_func.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Raw control-flow signals in the source include 1 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on + (int) test_func.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -Wno-return-type.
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
- Compiler options embedded in the testcase: -Wno-return-type.
- Inline expectation counts: dg-bogus=2.
