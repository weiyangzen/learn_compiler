# Research: sources/gcc/gcc/testsuite/obj-c++.dg/template-8.mm

## Purpose
This file is a GCC testsuite runtime testcase named `template-8.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `run` case, and the source exists to lock down interaction between Objective-C classes/objects and C++ templates. The leading file comment frames the intent as: Test that all pending instantiations have taken place before meta-data generation. Its assertions are expressed through concrete runtime checks, usually by returning success or calling `abort()` on mismatch. The main callable surface visible in this file is + (id) initialize, + alloc, - init, Base, destroy.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass.
- Objective-C implementations present in the file: MyRootClass.
- Method signatures that define the ObjC-facing API contract: + (id) initialize, + alloc, - init, - doSomething.
- C/C++ function entry points or helpers: Base, destroy, Subclass, main.
- Supporting language-level data structures and names: C/C++ aggregate/class names Base, T, Subclass.
- File-scope fixtures or globals that feed the testcase: alloc, init, doSomething.
- Key Objective-C++ constructs exercised directly: C++ class declarations.
- External API surface pulled in by `#include`: <objc/objc.h>, <objc/runtime.h>.

## Control flow
- The testcase normally enters through `main`, constructs a minimal object or value scenario, then terminates early with `abort()` or a nonzero return when the compiler-generated behavior is wrong.
- Raw control-flow signals in the source include 5 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on + (id) initialize, + alloc, - init, - doSomething.
- Named C/C++ helpers participating in the flow are Base, destroy, Subclass, main.

## Dependencies
- DejaGNU action is `dg-do run`.
- In-source compiler options shaping the scenario: -Wno-objc-root-class.
- Conditional skip or expected-failure gates: /* { dg-skip-if "No API#2 pre-Darwin9" { *-*-darwin[5-8]* } { "-fnext-runtime" } { "" } } */, /* { dg-xfail-run-if "Needs OBJC2 ABI" { *-*-darwin* && { lp64 && { ! objc2 } } } { "-fnext-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: <objc/objc.h>, <objc/runtime.h>.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Runtime coverage is intentionally narrow and hand-picked, so it proves the specific scenario in the file rather than the whole surrounding feature space.

## Test/build signals
- Harness mode: `dg-do run`.
- Compiler options embedded in the testcase: -Wno-objc-root-class.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
