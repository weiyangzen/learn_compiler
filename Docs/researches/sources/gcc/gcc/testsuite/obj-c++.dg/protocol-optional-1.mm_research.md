# Research: sources/gcc/gcc/testsuite/obj-c++.dg/protocol-optional-1.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `protocol-optional-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down optional protocol methods and selector checking. The leading file comment frames the intent as: Test that @optional for @protocol works. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome. The main callable surface visible in this file is + (int)classMethod, - (int)method, + (int)optionalClassMethod, function.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass.
- Objective-C implementations present in the file: MyRootClass.
- Protocol declarations or protocol names referenced in declarations: works, MyProtocol.
- Method signatures that define the ObjC-facing API contract: + (int)classMethod, - (int)method, + (int)optionalClassMethod, - (int)optionalMethod.
- C/C++ function entry points or helpers: function.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.
- Raw control-flow signals in the source include 3 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on + (int)classMethod, - (int)method, + (int)optionalClassMethod, - (int)optionalMethod.
- Named C/C++ helpers participating in the flow are function.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -Wno-objc-root-class.
- Header/runtime dependencies named directly in the file: <objc/objc.h>.
- The testcase lives inside the Objective-C++ protocol coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -Wno-objc-root-class.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
