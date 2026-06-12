# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-lookup-1.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `method-lookup-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down selector lookup rules when Objective-C messaging coexists with C++ member lookup. The leading file comment frames the intent as: "Class x" means that "x" responds to any class methods, and may also respond to instance methods because instance methods of the root class are class methods. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is + (id) classMethod, - (id) instanceMethod, + (id) classMethod2, test.

## Important APIs/data structures
- Objective-C interfaces declared here: must.
- Protocol declarations or protocol names referenced in declarations: MyProtocol, MyProtocol2.
- Method signatures that define the ObjC-facing API contract: + (id) classMethod, - (id) instanceMethod, + (id) classMethod2, - (id) instanceMethod2.
- C/C++ function entry points or helpers: test.
- Supporting language-level data structures and names: C/C++ aggregate/class names NotKnown.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers, C++ class declarations.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Message-dispatch or declaration flow is centered on + (id) classMethod, - (id) instanceMethod, + (id) classMethod2, - (id) instanceMethod2.
- Named C/C++ helpers participating in the flow are test.

## Dependencies
- DejaGNU action is `dg-do compile`.
- The testcase lives inside the Objective-C++ method/selector coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Inline expectation counts: dg-warning=9.
