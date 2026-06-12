# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-16.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `method-16.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C method typing, dispatch naming, and selector-related code generation. The leading file comment frames the intent as: Ensure that we indeed cannot obtain the value of a message send if the chosen method signature returns 'void'. There used to exist a cheesy hack that allowed it. While at it, check that the first lexically occurring method signature gets picked when sending messages to 'id'. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (void)initWithData:(Object1 *)data, - (id)initWithData:(Object1 *)data, - (id)initWithData:(Object2 *)data, foo.

## Important APIs/data structures
- Objective-C interfaces declared here: Object1, Object2, Object3.
- Method signatures that define the ObjC-facing API contract: - (void)initWithData:(Object1 *)data, - (id)initWithData:(Object1 *)data, - (id)initWithData:(Object2 *)data.
- C/C++ function entry points or helpers: foo.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Message-dispatch or declaration flow is centered on - (void)initWithData:(Object1 *)data, - (id)initWithData:(Object1 *)data, - (id)initWithData:(Object2 *)data.
- Named C/C++ helpers participating in the flow are foo.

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
- Inline expectation counts: dg-error=1, dg-warning=1, dg-message=3.
