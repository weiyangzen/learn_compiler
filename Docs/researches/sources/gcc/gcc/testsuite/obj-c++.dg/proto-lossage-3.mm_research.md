# Research: sources/gcc/gcc/testsuite/obj-c++.dg/proto-lossage-3.mm

## Purpose
This file is a GCC testsuite runtime testcase named `proto-lossage-3.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `run` case, and the source exists to lock down protocol conformance propagation and the avoidance of false diagnostics. The leading file comment frames the intent as: Crash due to descriptionFor(Instance|Class)Method applied to a protocol with no instance/class methods respectively. Problem report and original fix by richard@brainstorm.co.uk. Its assertions are expressed through concrete runtime checks, usually by returning success or calling `abort()` on mismatch. The main callable surface visible in this file is - name, + testMethod, - testMethod, main.

## Important APIs/data structures
- Objective-C interfaces declared here: MyClass.
- Protocol declarations or protocol names referenced in declarations: NoInstanceMethods, NoClassMethods.
- Method signatures that define the ObjC-facing API contract: - name, + testMethod, - testMethod.
- C/C++ function entry points or helpers: main.
- File-scope fixtures or globals that feed the testcase: name, testMethod.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers, selector literals.
- External API surface pulled in by `#include`: <objc/Protocol.h>, "../objc-obj-c++-shared/runtime.h".

## Control flow
- The testcase normally enters through `main`, constructs a minimal object or value scenario, then terminates early with `abort()` or a nonzero return when the compiler-generated behavior is wrong.
- Raw control-flow signals in the source include 1 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on - name, + testMethod, - testMethod.
- Named C/C++ helpers participating in the flow are main.

## Dependencies
- DejaGNU action is `dg-do run`.
- Conditional skip or expected-failure gates: /* { dg-xfail-run-if "Needs OBJC2 ABI" { *-*-darwin* && { lp64 && { ! objc2 } } } { "-fnext-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: <objc/Protocol.h>, "../objc-obj-c++-shared/runtime.h".
- The testcase lives inside the Objective-C++ protocol coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Runtime coverage is intentionally narrow and hand-picked, so it proves the specific scenario in the file rather than the whole surrounding feature space.

## Test/build signals
- Harness mode: `dg-do run`.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
