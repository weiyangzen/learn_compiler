# Research: sources/gcc/gcc/testsuite/obj-c++.dg/template-7.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `template-7.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down interaction between Objective-C classes/objects and C++ templates. The leading file comment frames the intent as: Test that objective-c++ does not confuse a template parameter named 'Object'. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome. The main callable surface visible in this file is checked_downcast.

## Important APIs/data structures
- Objective-C interfaces declared here: Object.
- C/C++ function entry points or helpers: checked_downcast.
- Supporting language-level data structures and names: C/C++ aggregate/class names objc_class, Object, pyobject_type, typedef aliases Class.
- Key Objective-C++ constructs exercised directly: C++ templates, C++ class declarations.

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.
- Raw control-flow signals in the source include 1 explicit `return` site(s).
- Named C/C++ helpers participating in the flow are checked_downcast.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -Wno-objc-root-class.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -Wno-objc-root-class.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
