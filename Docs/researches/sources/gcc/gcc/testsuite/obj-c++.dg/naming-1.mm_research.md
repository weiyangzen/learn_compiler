# Research: sources/gcc/gcc/testsuite/obj-c++.dg/naming-1.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `naming-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down identifier collision and name-resolution behavior in Objective-C++. The leading file comment frames the intent as: Testing for detecting duplicate ivars. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution.

## Important APIs/data structures
- Objective-C interfaces declared here: A, B, C, D.
- Supporting language-level data structures and names: C/C++ aggregate/class names S, typedef aliases i.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.

## Dependencies
- DejaGNU action is `dg-do compile`.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Inline expectation counts: dg-error=4, dg-message=4.
