# Research: sources/gcc/gcc/testsuite/obj-c++.dg/torture/tls/thr-init-3.mm

## Purpose
This file is a GCC testsuite runtime testcase named `thr-init-3.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/torture/tls`. DejaGNU drives it as a `run` case, and the source exists to lock down thread-local storage acceptance, initialization, or diagnostics in Objective-C++ mode. Its assertions are expressed through concrete runtime checks, usually by returning success or calling `abort()` on mismatch. The main callable surface visible in this file is - (int) fa:(int) n, main.

## Important APIs/data structures
- Objective-C interfaces declared here: tsObj.
- Objective-C implementations present in the file: tsObj.
- Method signatures that define the ObjC-facing API contract: - (int) fa:(int) n.
- C/C++ function entry points or helpers: main.
- Key Objective-C++ constructs exercised directly: thread-local storage declarations.
- External API surface pulled in by `#include`: "../../../objc-obj-c++-shared/TestsuiteObject.m".

## Control flow
- The testcase normally enters through `main`, constructs a minimal object or value scenario, then terminates early with `abort()` or a nonzero return when the compiler-generated behavior is wrong.
- Raw control-flow signals in the source include 1 `if` branch(es), 2 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on - (int) fa:(int) n.
- Named C/C++ helpers participating in the flow are main.

## Dependencies
- DejaGNU action is `dg-do run`.
- Effective-target requirements: tls.
- Conditional skip or expected-failure gates: /* { dg-xfail-run-if "Needs OBJC2 ABI" { *-*-darwin* && { lp64 && { ! objc2 } } } { "-fnext-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: "../../../objc-obj-c++-shared/TestsuiteObject.m".
- The testcase lives inside the Objective-C++ TLS coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- It also plugs into one focused subdirectory family, which means neighboring tests collectively cover the same language feature from parser, semantic, and code-generation angles.

## Risks
- Runtime coverage is intentionally narrow and hand-picked, so it proves the specific scenario in the file rather than the whole surrounding feature space.
- Torture variants add optimizer sensitivity, which is useful for catching regressions but can make failures harder to localize to one front-end decision.

## Test/build signals
- Harness mode: `dg-do run`.
- Effective-target gates: tls.
- Runtime failures are reported through explicit `abort()` calls rather than an external framework.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
