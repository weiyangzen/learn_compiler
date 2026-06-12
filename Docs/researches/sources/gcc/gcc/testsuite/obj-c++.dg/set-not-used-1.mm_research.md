# Research: sources/gcc/gcc/testsuite/obj-c++.dg/set-not-used-1.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `set-not-used-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down setter-generation or setter-usage warning paths. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (int) value, - (void) setValue: (int)number, main.

## Important APIs/data structures
- Objective-C interfaces declared here: obj.
- Objective-C implementations present in the file: obj.
- Method signatures that define the ObjC-facing API contract: - (int) value, - (void) setValue: (int)number.
- C/C++ function entry points or helpers: main.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Raw control-flow signals in the source include 2 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on - (int) value, - (void) setValue: (int)number.
- Named C/C++ helpers participating in the flow are main.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -Wunused-but-set-variable.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -Wunused-but-set-variable.
- Inline expectation counts: dg-warning=1, dg-bogus=2.
