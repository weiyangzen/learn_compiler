# Research: sources/gcc/gcc/testsuite/obj-c++.dg/protocol-inheritance-1.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `protocol-inheritance-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down protocol inheritance chains and inherited selector availability. The leading file comment frames the intent as: Test the -Wno-protocol flag. With this, at a class is accepted (with no warnings) as conforming to a protocol even if some protocol methods are implemented in the superclass. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (int)method, - (int)method2.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass, MySubClass, MySubClass2.
- Objective-C implementations present in the file: MyRootClass, MySubClass, MySubClass2.
- Protocol declarations or protocol names referenced in declarations: MyProtocol, MyProtocol2.
- Method signatures that define the ObjC-facing API contract: - (int)method, - (int)method2.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Raw control-flow signals in the source include 1 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on - (int)method, - (int)method2.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -Wno-protocol, -Wno-objc-root-class.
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
- Compiler options embedded in the testcase: -Wno-protocol, -Wno-objc-root-class.
- Inline expectation counts: dg-warning=3.
