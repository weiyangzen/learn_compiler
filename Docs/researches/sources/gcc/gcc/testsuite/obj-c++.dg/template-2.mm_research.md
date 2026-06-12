# Research: sources/gcc/gcc/testsuite/obj-c++.dg/template-2.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `template-2.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down interaction between Objective-C classes/objects and C++ templates. The leading file comment frames the intent as: Test if ObjC classes (and pointers thereto) can participate in C++ overloading. Correct handling of cv-qualifiers is key here. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome.

## Important APIs/data structures
- Objective-C interfaces declared here: foo.
- Supporting language-level data structures and names: C/C++ aggregate/class names bar, _Tp, allocator, typedef aliases pointer, const_pointer, reference, const_reference.
- File-scope fixtures or globals that feed the testcase: b, d.
- Key Objective-C++ constructs exercised directly: C++ templates, C++ class declarations.

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.
- Raw control-flow signals in the source include 2 explicit `return` site(s).

## Dependencies
- DejaGNU action is `dg-do compile`.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
