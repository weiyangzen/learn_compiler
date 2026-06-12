# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-3.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `method-3.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C method typing, dispatch naming, and selector-related code generation. The leading file comment frames the intent as: Do not warn about "slightly" mismatched method signatures if -Wstrict-selector-match is off. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome. The main callable surface visible in this file is - (id) meth1: (Base *)arg1, - (id) window, - (id) meth1: (Derived *)arg1, foo.

## Important APIs/data structures
- Objective-C interfaces declared here: Base, Derived.
- Method signatures that define the ObjC-facing API contract: - (id) meth1: (Base *)arg1, - (id) window, - (id) meth1: (Derived *)arg1, - (Base *) window.
- C/C++ function entry points or helpers: foo.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.
- Message-dispatch or declaration flow is centered on - (id) meth1: (Base *)arg1, - (id) window, - (id) meth1: (Derived *)arg1, - (Base *) window.
- Named C/C++ helpers participating in the flow are foo.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -Wno-strict-selector-match, -Wno-objc-root-class.
- Header/runtime dependencies named directly in the file: <objc/objc.h>.
- The testcase lives inside the Objective-C++ method/selector coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -Wno-strict-selector-match, -Wno-objc-root-class.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
