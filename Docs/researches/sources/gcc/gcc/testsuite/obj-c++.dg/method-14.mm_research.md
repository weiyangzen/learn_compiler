# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-14.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `method-14.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C method typing, dispatch naming, and selector-related code generation. The leading file comment frames the intent as: Check if casting the receiver type causes method lookup to succeed. This was broken in Objective-C++. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome. The main callable surface visible in this file is - (void)f, g.

## Important APIs/data structures
- Objective-C interfaces declared here: A, B.
- Method signatures that define the ObjC-facing API contract: - (void)f.
- C/C++ function entry points or helpers: g.

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.
- Message-dispatch or declaration flow is centered on - (void)f.
- Named C/C++ helpers participating in the flow are g.

## Dependencies
- DejaGNU action is `dg-do compile`.
- The testcase lives inside the Objective-C++ method/selector coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
