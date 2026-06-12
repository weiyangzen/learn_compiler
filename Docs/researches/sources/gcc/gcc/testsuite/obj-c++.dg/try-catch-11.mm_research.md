# Research: sources/gcc/gcc/testsuite/obj-c++.dg/try-catch-11.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `try-catch-11.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C exception syntax and control-flow lowering in Objective-C++. The leading file comment frames the intent as: Ensure that @try/@catch blocks do not mess with types of local objects (other than their volatile bits). The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (int)meth1, - (int)meth2, - (TestsuiteObject *)parm1: (id)p1 parm2: (id<Proto1>)p2.

## Important APIs/data structures
- Objective-C interfaces declared here: MyClass.
- Objective-C implementations present in the file: MyClass.
- Protocol declarations or protocol names referenced in declarations: Proto1, Proto2.
- Method signatures that define the ObjC-facing API contract: - (int)meth1, - (int)meth2, - (TestsuiteObject *)parm1: (id)p1 parm2: (id<Proto1>)p2.
- File-scope fixtures or globals that feed the testcase: mc2.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers, Objective-C exception regions, Objective-C catch clauses.
- External API surface pulled in by `#include`: "../objc-obj-c++-shared/TestsuiteObject.h".

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Raw control-flow signals in the source include 1 `@try` region(s), 1 `@catch` clause(s), 3 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on - (int)meth1, - (int)meth2, - (TestsuiteObject *)parm1: (id)p1 parm2: (id<Proto1>)p2.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -fobjc-exceptions.
- Header/runtime dependencies named directly in the file: "../objc-obj-c++-shared/TestsuiteObject.h".
- The testcase lives inside the Objective-C++ exception coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -fobjc-exceptions.
- Inline expectation counts: dg-warning=1.
