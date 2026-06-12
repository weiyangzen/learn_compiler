# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/dotsyntax-15.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `dotsyntax-15.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C 2 dot-syntax parsing, lookup, and runtime behavior. The leading file comment frames the intent as: Test dot-syntax with accessors to be looked up in protocols. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (int) countA, - (void) setCountA: (int)aNumber, - (int) countB, function, function2.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass, MySubClass.
- Protocol declarations or protocol names referenced in declarations: ProtocolA, ProtocolB, ProtocolC.
- Method signatures that define the ObjC-facing API contract: - (int) countA, - (void) setCountA: (int)aNumber, - (int) countB, - (void) setCountB: (int)aNumber, - (int) countC, - (void) setCountC: (int)aNumber, + (id) initialize, + (id) alloc, and 1 more.
- C/C++ function entry points or helpers: function, function2, function3, function4, function5.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers.
- External API surface pulled in by `#include`: <stdlib.h>, <objc/objc.h>, <objc/runtime.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Raw control-flow signals in the source include 5 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on - (int) countA, - (void) setCountA: (int)aNumber, - (int) countB, - (void) setCountB: (int)aNumber, - (int) countC, - (void) setCountC: (int)aNumber, and 3 more.
- Named C/C++ helpers participating in the flow are function, function2, function3, function4, function5.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Header/runtime dependencies named directly in the file: <stdlib.h>, <objc/objc.h>, <objc/runtime.h>.
- The testcase lives inside the Objective-C++ property and dot-syntax subtests, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.
- It also plugs into one focused subdirectory family, which means neighboring tests collectively cover the same language feature from parser, semantic, and code-generation angles.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Inline expectation counts: dg-error=4.
