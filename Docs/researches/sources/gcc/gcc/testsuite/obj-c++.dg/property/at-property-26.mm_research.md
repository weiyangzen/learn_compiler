# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/at-property-26.mm

## Purpose
This file is a GCC testsuite runtime testcase named `at-property-26.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `run` case, and the source exists to lock down @property declaration syntax, attributes, and semantic checks. The leading file comment frames the intent as: Test @properties in class extensions. Its assertions are expressed through concrete runtime checks, usually by returning success or calling `abort()` on mismatch. The main callable surface visible in this file is + (id) initialize, + (id) alloc, - (id) init, main.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass, MySubClass.
- Objective-C implementations present in the file: MyRootClass, MySubClass.
- Protocol declarations or protocol names referenced in declarations: count4.
- Property surface under test: . */ @property (getter=number4, setter=setNumber4:) int count4, (getter=number1, setter=setNumber1:) int count1, (getter=number2, setter=setNumber2:) int count2, (getter=number3, setter=setNumber3:) int count3.
- Method signatures that define the ObjC-facing API contract: + (id) initialize, + (id) alloc, - (id) init, - (int) number3, - (void) setNumber3: (int)value.
- C/C++ function entry points or helpers: main.
- Key Objective-C++ constructs exercised directly: Objective-C property declarations, property synthesis, protocol declarations or qualifiers.
- External API surface pulled in by `#include`: <stdlib.h>, <objc/objc.h>, <objc/runtime.h>.

## Control flow
- The testcase normally enters through `main`, constructs a minimal object or value scenario, then terminates early with `abort()` or a nonzero return when the compiler-generated behavior is wrong.
- Raw control-flow signals in the source include 4 `if` branch(es), 5 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on + (id) initialize, + (id) alloc, - (id) init, - (int) number3, - (void) setNumber3: (int)value.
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
