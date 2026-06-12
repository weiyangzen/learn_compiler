# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/dotsyntax-6.mm

## Purpose
This file is a GCC testsuite runtime testcase named `dotsyntax-6.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `run` case, and the source exists to lock down Objective-C 2 dot-syntax parsing, lookup, and runtime behavior. The leading file comment frames the intent as: Test nested 'dot syntax' (xxx.yyy.zzz or [xxx yyy].zzz). Its assertions are expressed through concrete runtime checks, usually by returning success or calling `abort()` on mismatch. The main callable surface visible in this file is + (id) initialize, + (MyRootClass *)sharedInstance, + (id) alloc, main.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass.
- Objective-C implementations present in the file: MyRootClass.
- Property surface under test: int b, (assign) MyRootClass *next.
- Method signatures that define the ObjC-facing API contract: + (id) initialize, + (MyRootClass *)sharedInstance, + (id) alloc, - (id) init, - (MyRootClass *)same, - (int) count, - (void) setCount: (int)count.
- C/C++ function entry points or helpers: main.
- Supporting language-level data structures and names: C/C++ aggregate/class names MyRootClass.
- File-scope fixtures or globals that feed the testcase: nil.
- Key Objective-C++ constructs exercised directly: Objective-C property declarations, property synthesis, C++ class declarations.
- External API surface pulled in by `#include`: <stdlib.h>, <objc/objc.h>, <objc/runtime.h>.

## Control flow
- The testcase normally enters through `main`, constructs a minimal object or value scenario, then terminates early with `abort()` or a nonzero return when the compiler-generated behavior is wrong.
- Raw control-flow signals in the source include 9 `if` branch(es), 7 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on + (id) initialize, + (MyRootClass *)sharedInstance, + (id) alloc, - (id) init, - (MyRootClass *)same, - (int) count, and 1 more.
- Named C/C++ helpers participating in the flow are main.

## Dependencies
- DejaGNU action is `dg-do run`.
- Conditional skip or expected-failure gates: /* { dg-xfail-run-if "Needs OBJC2 ABI" { *-*-darwin* && { lp64 && { ! objc2 } } } { "-fnext-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: <stdlib.h>, <objc/objc.h>, <objc/runtime.h>.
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
