# Research: sources/gcc/gcc/testsuite/obj-c++.dg/strings/const-cfstring-2.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `const-cfstring-2.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/strings`. DejaGNU drives it as a `compile target *-*-darwin*` case, and the source exists to lock down lowering of Objective-C constant strings into CoreFoundation-style representations. The leading file comment frames the intent as: Test the -Wnonportable-cfstrings option, which should give warnings if non-ASCII characters are embedded in constant CFStrings. This will only work on MacOS X 10.2 and later. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is foo.

## Important APIs/data structures
- C/C++ function entry points or helpers: foo.
- External API surface pulled in by `#include`: "../../objc-obj-c++-shared/F-NSString.h", "../../objc-obj-c++-shared/CF-CFString.h".

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Named C/C++ helpers participating in the flow are foo.

## Dependencies
- DejaGNU action is `dg-do compile target *-*-darwin*`.
- In-source compiler options shaping the scenario: -ftrack-macro-expansion=0 -mconstant-cfstrings -Wnonportable-cfstrings.
- Conditional skip or expected-failure gates: /* { dg-skip-if "NeXT only" { *-*-* } { "-fgnu-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: "../../objc-obj-c++-shared/F-NSString.h", "../../objc-obj-c++-shared/CF-CFString.h".
- The testcase lives inside the Objective-C++ constant-string coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.
- It also plugs into one focused subdirectory family, which means neighboring tests collectively cover the same language feature from parser, semantic, and code-generation angles.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile target *-*-darwin*`.
- Compiler options embedded in the testcase: -ftrack-macro-expansion=0 -mconstant-cfstrings -Wnonportable-cfstrings.
- Inline expectation counts: dg-warning=6.
