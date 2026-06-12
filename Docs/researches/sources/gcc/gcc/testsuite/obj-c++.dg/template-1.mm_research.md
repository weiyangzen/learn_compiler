# Research: sources/gcc/gcc/testsuite/obj-c++.dg/template-1.mm

## Purpose
This file is a GCC testsuite runtime testcase named `template-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `run` case, and the source exists to lock down interaction between Objective-C classes/objects and C++ templates. The leading file comment frames the intent as: Test for using ObjC classes as C++ template parameters. Its assertions are expressed through concrete runtime checks, usually by returning success or calling `abort()` on mismatch. The main callable surface visible in this file is - (int) meth, Templ, main.

## Important APIs/data structures
- Objective-C interfaces declared here: Base, Derived.
- Objective-C implementations present in the file: Base, Derived.
- Method signatures that define the ObjC-facing API contract: - (int) meth.
- C/C++ function entry points or helpers: Templ, main.
- Supporting language-level data structures and names: C/C++ aggregate/class names T, Templ.
- File-scope fixtures or globals that feed the testcase: count.
- Local macro helpers: CHECK_IF.
- Key Objective-C++ constructs exercised directly: C++ templates, C++ class declarations.
- External API surface pulled in by `#include`: "../objc-obj-c++-shared/TestsuiteObject.m", <stdlib.h>.

## Control flow
- The testcase normally enters through `main`, constructs a minimal object or value scenario, then terminates early with `abort()` or a nonzero return when the compiler-generated behavior is wrong.
- Raw control-flow signals in the source include 3 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on - (int) meth.
- Named C/C++ helpers participating in the flow are Templ, main.

## Dependencies
- DejaGNU action is `dg-do run`.
- Conditional skip or expected-failure gates: /* { dg-xfail-run-if "Needs OBJC2 ABI" { *-*-darwin* && { lp64 && { ! objc2 } } } { "-fnext-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: "../objc-obj-c++-shared/TestsuiteObject.m", <stdlib.h>.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Runtime coverage is intentionally narrow and hand-picked, so it proves the specific scenario in the file rather than the whole surrounding feature space.

## Test/build signals
- Harness mode: `dg-do run`.
- Runtime failures are reported through explicit `abort()` calls rather than an external framework.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
