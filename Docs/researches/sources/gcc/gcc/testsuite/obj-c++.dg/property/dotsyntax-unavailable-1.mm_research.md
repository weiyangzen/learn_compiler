# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/dotsyntax-unavailable-1.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `dotsyntax-unavailable-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C 2 dot-syntax parsing, lookup, and runtime behavior. The leading file comment frames the intent as: Test __attribute__ ((unavailable)). The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is + (int) classCount __attribute__ ((unavailable)), + (void) setClassCount: (int)value __attribute__ ((unavailable)), - (int) count __attribute__ ((unavailable)), foo.

## Important APIs/data structures
- Objective-C interfaces declared here: MyClass.
- Method signatures that define the ObjC-facing API contract: + (int) classCount __attribute__ ((unavailable)), + (void) setClassCount: (int)value __attribute__ ((unavailable)), - (int) count __attribute__ ((unavailable)), - (void) setCount: (int)value __attribute__ ((unavailable)), - (int) classCount2, - (void) setClassCount2: (int)value, - (int) count2, - (void) setCount2: (int)value.
- C/C++ function entry points or helpers: foo.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Raw control-flow signals in the source include 4 `if` branch(es).
- Message-dispatch or declaration flow is centered on + (int) classCount __attribute__ ((unavailable)), + (void) setClassCount: (int)value __attribute__ ((unavailable)), - (int) count __attribute__ ((unavailable)), - (void) setCount: (int)value __attribute__ ((unavailable)), - (int) classCount2, - (void) setClassCount2: (int)value, and 2 more.
- Named C/C++ helpers participating in the flow are foo.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Header/runtime dependencies named directly in the file: <objc/objc.h>.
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
