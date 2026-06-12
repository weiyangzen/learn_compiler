# Research: sources/gcc/gcc/testsuite/obj-c++.dg/tls/diag-2.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `diag-2.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/tls`. DejaGNU drives it as a `compile` case, and the source exists to lock down thread-local storage acceptance, initialization, or diagnostics in Objective-C++ mode. The leading file comment frames the intent as: Invalid __thread specifiers. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is foo, f4.

## Important APIs/data structures
- C/C++ function entry points or helpers: foo, f4.
- Supporting language-level data structures and names: C/C++ aggregate/class names A, typedef aliases g4.
- File-scope fixtures or globals that feed the testcase: g1, g2, g3.
- Key Objective-C++ constructs exercised directly: thread-local storage declarations.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Named C/C++ helpers participating in the flow are foo, f4.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Effective-target requirements: tls.
- The testcase lives inside the Objective-C++ TLS coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.
- It also plugs into one focused subdirectory family, which means neighboring tests collectively cover the same language feature from parser, semantic, and code-generation angles.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Effective-target gates: tls.
- Inline expectation counts: dg-error=14.
