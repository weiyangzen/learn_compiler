# Research: sources/gcc/gcc/testsuite/obj-c++.dg/objc-gc-3.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `objc-gc-3.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C garbage-collection or memory-management mode handling. The leading file comment frames the intent as: Test looking up fields in superclasses in the context of write-barriers (where component references get rewritten). The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome. The main callable surface visible in this file is - (BOOL)readFromFile:(const char *)fileName ofType:(const char *)type.

## Important APIs/data structures
- Objective-C interfaces declared here: MyDocument, MyFileDocument, MyTextFileDocument, MyRTFFileDocument.
- Objective-C implementations present in the file: MyRTFFileDocument.
- Method signatures that define the ObjC-facing API contract: - (BOOL)readFromFile:(const char *)fileName ofType:(const char *)type.
- Supporting language-level data structures and names: C/C++ aggregate/class names MyWindow, __tfdFlags.
- Key Objective-C++ constructs exercised directly: C++ class declarations.
- External API surface pulled in by `#include`: "../objc-obj-c++-shared/TestsuiteObject.h", "../objc-obj-c++-shared/runtime.h".

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.
- Raw control-flow signals in the source include 2 `if` branch(es), 3 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on - (BOOL)readFromFile:(const char *)fileName ofType:(const char *)type.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -fobjc-gc.
- Conditional skip or expected-failure gates: /* { dg-skip-if "GC API is an error from Darwin16." { *-*-darwin1[6-9]* *-*-darwin2* } { "-fnext-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: "../objc-obj-c++-shared/TestsuiteObject.h", "../objc-obj-c++-shared/runtime.h".
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -fobjc-gc.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
