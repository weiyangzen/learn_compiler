# Research: sources/gcc/gcc/testsuite/obj-c++.dg/template-6.mm

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `template-6.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down interaction between Objective-C classes/objects and C++ templates. The leading file comment frames the intent as: Test that extern template does not get emitted. The observable contract is the generated backend artifact, captured through assembler or dump scans in `dg-final` directives. The main callable surface visible in this file is ident, abcde.

## Important APIs/data structures
- C/C++ function entry points or helpers: ident, abcde.
- Supporting language-level data structures and names: C/C++ aggregate/class names Foo.
- File-scope fixtures or globals that feed the testcase: int.
- Key Objective-C++ constructs exercised directly: C++ templates.

## Control flow
- Execution flow inside the source is intentionally shallow because the test delegates final validation to dump or assembler scans after compilation.
- Raw control-flow signals in the source include 2 explicit `return` site(s).
- Named C/C++ helpers participating in the flow are ident, abcde.
- Final verification is performed by DejaGNU scan directives such as .globl __ZN3FooIiE5identEi, so backend output becomes part of the control path.

## Dependencies
- DejaGNU action is `dg-do compile`.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Backend-facing integration is explicit through scan directives such as .globl __ZN3FooIiE5identEi, which couple the test to emitted assembler or internal dump text.

## Risks
- Scan-based checks validate emitted text such as .globl __ZN3FooIiE5identEi; they are strong regression guards but can be brittle if harmless internal naming or formatting changes.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Post-build artifact checks: .globl __ZN3FooIiE5identEi.
- Inline expectation counts: dg-final=1.
