# Research: sources/gcc/gcc/testsuite/obj-c++.dg/proto-qual-1.mm

## Purpose
This file is a GCC testsuite runtime testcase named `proto-qual-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `run` case, and the source exists to lock down protocol-qualified type compatibility and conversions. The leading file comment frames the intent as: Check that protocol qualifiers are compiled and encoded properly. Its assertions are expressed through concrete runtime checks, usually by returning success or calling `abort()` on mismatch. The main callable surface visible in this file is + (oneway void)retainArgument:(out bycopy id)arg1 with:(in signed char **)arg2, - (bycopy) address:(byref inout id)location with:(out short unsigned **)arg2, + (oneway void)retainArgument:(out bycopy id)arg with:(in signed char **)arg2, scan_initial, main.

## Important APIs/data structures
- Objective-C interfaces declared here: Foo.
- Objective-C implementations present in the file: Foo.
- Protocol declarations or protocol names referenced in declarations: Retain.
- Method signatures that define the ObjC-facing API contract: + (oneway void)retainArgument:(out bycopy id)arg1 with:(in signed char **)arg2, - (bycopy) address:(byref inout id)location with:(out short unsigned **)arg2, + (oneway void)retainArgument:(out bycopy id)arg with:(in signed char **)arg2.
- C/C++ function entry points or helpers: scan_initial, main.
- Supporting language-level data structures and names: C/C++ aggregate/class names objc_method_description.
- File-scope fixtures or globals that feed the testcase: proto, meth, meth_object, offs7.
- Local macro helpers: ROUND, aligned_sizeof, CHECK_IF.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers, selector literals.
- External API surface pulled in by `#include`: <stdio.h>, <stdlib.h>, "../objc-obj-c++-shared/runtime.h", <objc/Protocol.h>.

## Control flow
- The testcase normally enters through `main`, constructs a minimal object or value scenario, then terminates early with `abort()` or a nonzero return when the compiler-generated behavior is wrong.
- Raw control-flow signals in the source include 2 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on + (oneway void)retainArgument:(out bycopy id)arg1 with:(in signed char **)arg2, - (bycopy) address:(byref inout id)location with:(out short unsigned **)arg2, + (oneway void)retainArgument:(out bycopy id)arg with:(in signed char **)arg2.
- Named C/C++ helpers participating in the flow are scan_initial, main.

## Dependencies
- DejaGNU action is `dg-do run`.
- In-source compiler options shaping the scenario: -Wno-objc-root-class.
- Conditional skip or expected-failure gates: /* { dg-xfail-run-if "Needs OBJC2 ABI" { *-*-darwin* && { lp64 && { ! objc2 } } } { "-fnext-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: <stdio.h>, <stdlib.h>, "../objc-obj-c++-shared/runtime.h", <objc/Protocol.h>.
- The testcase lives inside the Objective-C++ protocol coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Runtime coverage is intentionally narrow and hand-picked, so it proves the specific scenario in the file rather than the whole surrounding feature space.

## Test/build signals
- Harness mode: `dg-do run`.
- Compiler options embedded in the testcase: -Wno-objc-root-class.
- Runtime failures are reported through explicit `abort()` calls rather than an external framework.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
