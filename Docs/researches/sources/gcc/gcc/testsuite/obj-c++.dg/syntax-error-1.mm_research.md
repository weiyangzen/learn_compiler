# Research: sources/gcc/gcc/testsuite/obj-c++.dg/syntax-error-1.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `syntax-error-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down parser recovery after malformed Objective-C++ syntax. The leading file comment frames the intent as: Graceful handling of a syntax error. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (void) foo2, - (void) foo2 NXLog("Hello, world!").

## Important APIs/data structures
- Objective-C interfaces declared here: Test2.
- Objective-C implementations present in the file: Test2.
- Method signatures that define the ObjC-facing API contract: - (void) foo2, - (void) foo2 NXLog("Hello, world!").
- Supporting language-level data structures and names: C/C++ aggregate/class names foo.
- Local macro helpers: OBJECT.
- Key Objective-C++ constructs exercised directly: C++ class declarations.
- External API surface pulled in by `#include`: "../objc-obj-c++-shared/F-NSObject.h", <objc/Object.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Message-dispatch or declaration flow is centered on - (void) foo2, - (void) foo2 NXLog("Hello, world!").

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -std=gnu++11 -Wno-expansion-to-defined -Wno-variadic-macros.
- Header/runtime dependencies named directly in the file: "../objc-obj-c++-shared/F-NSObject.h", <objc/Object.h>.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -std=gnu++11 -Wno-expansion-to-defined -Wno-variadic-macros.
- Inline expectation counts: dg-error=3.
