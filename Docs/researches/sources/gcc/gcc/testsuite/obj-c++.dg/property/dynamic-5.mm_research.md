# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/dynamic-5.mm

## Purpose
This file is a GCC testsuite runtime testcase named `dynamic-5.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `run` case, and the source exists to lock down @dynamic property declarations and their diagnostic/runtime contract. The leading file comment frames the intent as: Test @dynamic in the real scenario where a class declares a @property, uses @dynamic to avoid implementing it, then subclasses implement it. Its assertions are expressed through concrete runtime checks, usually by returning success or calling `abort()` on mismatch. The main callable surface visible in this file is + (id) initialize, + (id) alloc, - (id) init, main.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass, Test.
- Objective-C implementations present in the file: MyRootClass, Test.
- Property surface under test: , uses @dynamic to avoid implementing it, then subclasses implement it. */ #include <objc/objc.h> #include <objc/runtime.h> #include <stdlib.h> @interface MyRootClass { Class isa, int a.
- Method signatures that define the ObjC-facing API contract: + (id) initialize, + (id) alloc, - (id) init.
- C/C++ function entry points or helpers: main.
- Key Objective-C++ constructs exercised directly: Objective-C property declarations, property synthesis, dynamic property declarations.
- External API surface pulled in by `#include`: <objc/objc.h>, <objc/runtime.h>, <stdlib.h>.

## Control flow
- The testcase normally enters through `main`, constructs a minimal object or value scenario, then terminates early with `abort()` or a nonzero return when the compiler-generated behavior is wrong.
- Raw control-flow signals in the source include 1 `if` branch(es), 4 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on + (id) initialize, + (id) alloc, - (id) init.
- Named C/C++ helpers participating in the flow are main.

## Dependencies
- DejaGNU action is `dg-do run`.
- Conditional skip or expected-failure gates: /* { dg-xfail-run-if "Needs OBJC2 ABI" { *-*-darwin* && { lp64 && { ! objc2 } } } { "-fnext-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: <objc/objc.h>, <objc/runtime.h>, <stdlib.h>.
- The testcase lives inside the Objective-C++ property and dot-syntax subtests, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- It also plugs into one focused subdirectory family, which means neighboring tests collectively cover the same language feature from parser, semantic, and code-generation angles.

## Risks
- Runtime coverage is intentionally narrow and hand-picked, so it proves the specific scenario in the file rather than the whole surrounding feature space.

## Test/build signals
- Harness mode: `dg-do run`.
- Runtime failures are reported through explicit `abort()` calls rather than an external framework.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
