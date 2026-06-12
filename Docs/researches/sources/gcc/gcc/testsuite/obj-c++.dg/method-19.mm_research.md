# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-19.mm

## Purpose
This file is a GCC testsuite runtime testcase named `method-19.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `run` case, and the source exists to lock down Objective-C method typing, dispatch naming, and selector-related code generation. The leading file comment frames the intent as: Test if instance methods of root classes are used as class methods, if no "real" methods are found. For receivers of type 'id' and 'Class', all root classes must be considered. Its assertions are expressed through concrete runtime checks, usually by returning success or calling `abort()` on mismatch. The main callable surface visible in this file is - (const char *) method4, + (const char *) method2, - (const char *) method1, main.

## Important APIs/data structures
- Objective-C interfaces declared here: Root, Derived.
- Objective-C implementations present in the file: Root, Derived.
- Protocol declarations or protocol names referenced in declarations: Proto.
- Method signatures that define the ObjC-facing API contract: - (const char *) method4, + (const char *) method2, - (const char *) method1, - (const char *) method2, - (const char *) method3, + initialize.
- C/C++ function entry points or helpers: main.
- Local macro helpers: CHECK_IF.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers.
- External API surface pulled in by `#include`: <objc/objc.h>, "../objc-obj-c++-shared/runtime.h", <stdlib.h>, <string.h>.

## Control flow
- The testcase normally enters through `main`, constructs a minimal object or value scenario, then terminates early with `abort()` or a nonzero return when the compiler-generated behavior is wrong.
- Raw control-flow signals in the source include 9 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on - (const char *) method4, + (const char *) method2, - (const char *) method1, - (const char *) method2, - (const char *) method3, + initialize.
- Named C/C++ helpers participating in the flow are main.

## Dependencies
- DejaGNU action is `dg-do run`.
- In-source compiler options shaping the scenario: -Wno-objc-root-class.
- Conditional skip or expected-failure gates: /* { dg-xfail-run-if "Needs OBJC2 ABI" { *-*-darwin* && { lp64 && { ! objc2 } } } { "-fnext-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: <objc/objc.h>, "../objc-obj-c++-shared/runtime.h", <stdlib.h>, <string.h>.
- The testcase lives inside the Objective-C++ method/selector coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Runtime coverage is intentionally narrow and hand-picked, so it proves the specific scenario in the file rather than the whole surrounding feature space.

## Test/build signals
- Harness mode: `dg-do run`.
- Compiler options embedded in the testcase: -Wno-objc-root-class.
- Runtime failures are reported through explicit `abort()` calls rather than an external framework.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
