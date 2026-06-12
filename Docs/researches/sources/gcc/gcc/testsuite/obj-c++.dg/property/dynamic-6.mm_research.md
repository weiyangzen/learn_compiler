# Research: sources/gcc/gcc/testsuite/obj-c++.dg/property/dynamic-6.mm

## Purpose
This file is a GCC testsuite compile-only testcase named `dynamic-6.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg/property`. DejaGNU drives it as a `compile` case, and the source exists to lock down @dynamic property declarations and their diagnostic/runtime contract. The leading file comment frames the intent as: Test case when an accessor from a @property matches a method required by a protocol. If the @property is @dynamic, then no warning should be generated. The test is intentionally small and compile-focused so one parser, semantic-analysis, or lowering rule dominates the outcome. The main callable surface visible in this file is - (int) count.

## Important APIs/data structures
- Objective-C interfaces declared here: MyRootClass.
- Objective-C implementations present in the file: MyRootClass.
- Protocol declarations or protocol names referenced in declarations: Count.
- Property surface under test: matches a method required by a protocol. If the @property is @dynamic, then no warning should be generated. */ #include <objc/objc.h> #include <objc/runtime.h> #include <stdlib.h> @protocol Count - (int) count, int count.
- Method signatures that define the ObjC-facing API contract: - (int) count.
- Key Objective-C++ constructs exercised directly: Objective-C property declarations, dynamic property declarations, protocol declarations or qualifiers.
- External API surface pulled in by `#include`: <objc/objc.h>, <objc/runtime.h>, <stdlib.h>.

## Control flow
- The file is mostly declarative: top-level declarations and a few helpers are enough to expose the compiler rule being guarded.
- Message-dispatch or declaration flow is centered on - (int) count.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Header/runtime dependencies named directly in the file: <objc/objc.h>, <objc/runtime.h>, <stdlib.h>.
- The testcase lives inside the Objective-C++ property and dot-syntax subtests, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- It also plugs into one focused subdirectory family, which means neighboring tests collectively cover the same language feature from parser, semantic, and code-generation angles.

## Risks
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- The build signal is mainly successful compilation under Objective-C++ with the listed target/runtime options.
