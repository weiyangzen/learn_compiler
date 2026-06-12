# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-12.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `method-12.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C method typing, dispatch naming, and selector-related code generation. The leading file comment frames the intent as: Check that sending messages to variables of type 'Class' does not involve instance methods, unless they reside in root classes. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (unsigned)port, - (Object *)port, + (Protocol *)port, foo.

## Important APIs/data structures
- Objective-C interfaces declared here: Base, Derived.
- Method signatures that define the ObjC-facing API contract: - (unsigned)port, - (Object *)port, + (Protocol *)port, - (id)starboard.
- C/C++ function entry points or helpers: foo.
- External API surface pulled in by `#include`: <objc/Protocol.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Message-dispatch or declaration flow is centered on - (unsigned)port, - (Object *)port, + (Protocol *)port, - (id)starboard.
- Named C/C++ helpers participating in the flow are foo.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -Wstrict-selector-match, -Wno-objc-root-class.
- Conditional skip or expected-failure gates: /* { dg-skip-if "Object interface removed" { *-*-darwin[1-2]* && { lp64 } } { "-fnext-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: <objc/Protocol.h>.
- The testcase lives inside the Objective-C++ method/selector coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -Wstrict-selector-match, -Wno-objc-root-class.
- Inline expectation counts: dg-error=1, dg-warning=3, dg-message=2.
