# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/synthesize-1.mm

## Purpose
This file is a GCC testsuite diagnostic testcase named `synthesize-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `compile` case, and the source exists to lock down @synthesize-backed property generation and ivar/type matching. The leading file comment frames the intent as: Some of the @synthesize above will fail due to syntax errors. The compiler will then complain that the methods implementing the properties are missing. That is correct, but we are not interested. The following ones shut up the compiler. The pass condition is semantic or parser diagnostics annotated inline, so the source shape matters more than execution. The main callable surface visible in this file is - (int) v1, - (void) setV1: (int)a, - (int) v2.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass, Test.
- Objective-C implementations present in the file: MyRootClass, Test.
- Property surface under test: int v1, int v2, int v3, int v4, int v5, int v6, int v7, int v8.
- Method signatures that define the ObjC-facing API contract: - (int) v1, - (void) setV1: (int)a, - (int) v2, - (void) setV2: (int)a, - (int) v3, - (void) setV3: (int)a.
- Key Objective-C++ constructs exercised directly: Objective-C property declarations, property synthesis.
- External API surface pulled in by `#include`: <objc/objc.h>.

## Control flow
- Runtime flow is secondary here; the effective path is parsing and semantic analysis until GCC reaches the annotated source locations and emits or suppresses the expected diagnostics.
- Raw control-flow signals in the source include 3 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on - (int) v1, - (void) setV1: (int)a, - (int) v2, - (void) setV2: (int)a, - (int) v3, - (void) setV3: (int)a.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Header/runtime dependencies named directly in the file: <objc/objc.h>.
- The testcase lives inside the Objective-C++ property and dot-syntax subtests, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Front-end integration happens at specific source locations because expected diagnostics are attached to exact lines or expressions.
- It also plugs into one focused subdirectory family, which means neighboring tests collectively cover the same language feature from parser, semantic, and code-generation angles.

## Risks
- Diagnostic expectations are tied to exact wording or location behavior, so benign parser wording changes can cause failures even when semantics remain acceptable.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Inline expectation counts: dg-error=4.
