# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/dotsyntax-11.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `dotsyntax-11.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C 2 dot-syntax parsing, lookup, and runtime behavior. The leading file comment frames the intent as: Test the error reporting for the dot-syntax in the scenario where we have a setter, but not a getter, yet a getter is requested. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is + (id) initialize, + (id) alloc, - (id) init.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass, MySubClass.
- Objective-C implementations present in the file: MyRootClass, MySubClass.
- Method signatures that define the ObjC-facing API contract: + (id) initialize, + (id) alloc, - (id) init, - (void) setCount: (int)count, + (void) setClassCount: (int)count, + (int) testMe, - (int) testMe.
- File-scope fixtures or globals that feed the testcase: c.
- External API surface pulled in by `#include`: <stdlib.h>, <objc/objc.h>, <objc/runtime.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Raw control-flow signals in the source include 2 `if` branch(es), 5 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on + (id) initialize, + (id) alloc, - (id) init, - (void) setCount: (int)count, + (void) setClassCount: (int)count, + (int) testMe, and 1 more.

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
- Runtime failures are reported through explicit `abort()` calls rather than an external framework.
