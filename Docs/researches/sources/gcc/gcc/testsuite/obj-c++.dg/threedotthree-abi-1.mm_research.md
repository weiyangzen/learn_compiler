# Research: sources/gcc/gcc/testsuite/obj-c++.dg/threedotthree-abi-1.mm

## Purpose
This file is a GCC testsuite runtime testcase named `threedotthree-abi-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `run target *-*-darwin*` case, and the source exists to lock down an Objective-C++ ABI-sensitive code-generation edge case. The leading file comment frames the intent as: This file tests that things are encoded using the gcc-3.3 ABI which is only used by the NeXT runtime. Its assertions are expressed through concrete runtime checks, usually by returning success or calling `abort()` on mismatch. The main callable surface visible in this file is -(oneway void)methodCall_On:(in bycopy id)someValue_On, -(oneway void)methodCall_nO:(bycopy in id)someValue_nO, -(oneway void)methodCall_Oo:(out bycopy id)someValue_Oo, main.

## Important APIs/data structures
- Objective-C interfaces declared here: ObjCClass.
- Objective-C implementations present in the file: ObjCClass.
- Protocol declarations or protocol names referenced in declarations: CommonProtocol.
- Method signatures that define the ObjC-facing API contract: -(oneway void)methodCall_On:(in bycopy id)someValue_On, -(oneway void)methodCall_nO:(bycopy in id)someValue_nO, -(oneway void)methodCall_Oo:(out bycopy id)someValue_Oo, -(oneway void)methodCall_oO:(bycopy out id)someValue_oO, -(oneway void)methodCall_rn:(in const id)someValue_rn, -(oneway void)methodCall_oOn:(in bycopy out id)someValue_oOn.
- C/C++ function entry points or helpers: main.
- Supporting language-level data structures and names: C/C++ aggregate/class names objc_method_description.
- File-scope fixtures or globals that feed the testcase: meth, meth_object.
- Key Objective-C++ constructs exercised directly: protocol declarations or qualifiers, selector literals.
- External API surface pulled in by `#include`: <stdio.h>, <string.h>, "../objc-obj-c++-shared/runtime.h".

## Control flow
- The testcase normally enters through `main`, constructs a minimal object or value scenario, then terminates early with `abort()` or a nonzero return when the compiler-generated behavior is wrong.
- Raw control-flow signals in the source include 6 `if` branch(es), 1 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on -(oneway void)methodCall_On:(in bycopy id)someValue_On, -(oneway void)methodCall_nO:(bycopy in id)someValue_nO, -(oneway void)methodCall_Oo:(out bycopy id)someValue_Oo, -(oneway void)methodCall_oO:(bycopy out id)someValue_oO, -(oneway void)methodCall_rn:(in const id)someValue_rn, -(oneway void)methodCall_oOn:(in bycopy out id)someValue_oOn.
- Named C/C++ helpers participating in the flow are main.

## Dependencies
- DejaGNU action is `dg-do run target *-*-darwin*`.
- Effective-target requirements: ilp32.
- In-source compiler options shaping the scenario: -Wno-objc-root-class.
- Conditional skip or expected-failure gates: /* { dg-skip-if "" { *-*-* } { "-fgnu-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: <stdio.h>, <string.h>, "../objc-obj-c++-shared/runtime.h".
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.

## Risks
- Runtime coverage is intentionally narrow and hand-picked, so it proves the specific scenario in the file rather than the whole surrounding feature space.

## Test/build signals
- Harness mode: `dg-do run target *-*-darwin*`.
- Compiler options embedded in the testcase: -Wno-objc-root-class.
- Effective-target gates: ilp32.
- Runtime failures are reported through explicit `abort()` calls rather than an external framework.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
