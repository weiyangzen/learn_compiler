# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-namespace-1.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `method-namespace-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down how Objective-C class or method names behave alongside C++ namespaces. The leading file comment frames the intent as: Test for usage of namespace inside @implementation. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome. The main callable surface visible in this file is - (void) GARF, foo1, foo2.

## Important APIs/data structures
- Objective-C interfaces declared here: MyDocument.
- Objective-C implementations present in the file: MyDocument.
- Method signatures that define the ObjC-facing API contract: - (void) GARF.
- C/C++ function entry points or helpers: foo1, foo2, foo3.
- Supporting language-level data structures and names: namespaces STD.
- File-scope fixtures or globals that feed the testcase: STD.
- Key Objective-C++ constructs exercised directly: C++ namespaces.

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.
- Message-dispatch or declaration flow is centered on - (void) GARF.
- Named C/C++ helpers participating in the flow are foo1, foo2, foo3.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -Wno-objc-root-class.
- The testcase lives inside the Objective-C++ method/selector coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -Wno-objc-root-class.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
