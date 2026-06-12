# Research: sources/gcc/gcc/testsuite/obj-c++.dg/plugin/diagnostic-test-expressions-1.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `diagnostic-test-expressions-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/plugin`. DejaGNU drives it as a `compile` case, and the source exists to lock down diagnostic range reporting for Objective-C expressions under the GCC plugin harness. The leading file comment frames the intent as: This file is similar to diagnostic-test-expressions-1.c (see the notes in that file); this file adds test coverage for various Objective C constructs. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (int) func0, - (int) func1:(int)i, + (int) func2.

## Important APIs/data structures
- Objective-C interfaces declared here: tests.
- Objective-C implementations present in the file: tests.
- Protocol declarations or protocol names referenced in declarations: prot.
- Method signatures that define the ObjC-facing API contract: - (int) func0, - (int) func1:(int)i, + (int) func2, - (void) test_sending_messages, + (void) test_class_dot_name, - (void) test_at_selector, - (void) test_at_protocol:(int)i, - (void) test_at_encode:(int)i.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers, selector literals, type-encoding literals.
- External API surface pulled in by `#include`: <objc/runtime.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Raw control-flow signals in the source include 3 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on - (int) func0, - (int) func1:(int)i, + (int) func2, - (void) test_sending_messages, + (void) test_class_dot_name, - (void) test_at_selector, and 2 more.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -O -fdiagnostics-show-caret, -Wno-objc-root-class.
- Header/runtime dependencies named directly in the file: <objc/runtime.h>.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.
- This file additionally integrates with the diagnostic-expression plugin harness, so expression range metadata is part of the observable compiler contract.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -O -fdiagnostics-show-caret, -Wno-objc-root-class.
- Inline expectation counts: dg-warning=7.
