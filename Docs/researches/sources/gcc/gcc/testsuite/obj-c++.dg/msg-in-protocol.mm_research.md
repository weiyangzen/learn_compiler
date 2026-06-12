# Research: sources/gcc/gcc/testsuite/obj-c++.dg/msg-in-protocol.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `msg-in-protocol.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down protocol parsing around message-expression syntax. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome. The main callable surface visible in this file is - (void)bang, foo.

## Important APIs/data structures
- Protocol declarations or protocol names referenced in declarations: Bar.
- Method signatures that define the ObjC-facing API contract: - (void)bang.
- C/C++ function entry points or helpers: foo.
- Supporting language-level data structures and names: C/C++ aggregate/class names Foo.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers, C++ class declarations.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.
- Message-dispatch or declaration flow is centered on - (void)bang.
- Named C/C++ helpers participating in the flow are foo.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Header/runtime dependencies named directly in the file: <objc/objc.h>.
- The testcase lives inside the Objective-C++ method/selector coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
