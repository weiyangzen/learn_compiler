# Research: sources/gcc/gcc/testsuite/obj-c++.dg/no-extra-load.mm

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `no-extra-load.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down code generation around Objective-C messaging without redundant runtime helper loads. The leading file comment frames the intent as: Radar 3926484. The observable contract is the generated backend artifact, captured through assembler or dump scans in `dg-final` directives. The main callable surface visible in this file is - (void) greet: (const char *)msg, main.

## Important APIs/data structures
- Objective-C interfaces declared here: Greeter.
- Objective-C implementations present in the file: Greeter.
- Method signatures that define the ObjC-facing API contract: - (void) greet: (const char *)msg.
- C/C++ function entry points or helpers: main.
- External API surface pulled in by `#include`: "../objc-obj-c++-shared/TestsuiteObject.h", <iostream>.

## Control flow
- Execution flow inside the source is intentionally shallow because the test delegates final validation to dump or assembler scans after compilation.
- Message-dispatch or declaration flow is centered on - (void) greet: (const char *)msg.
- Named C/C++ helpers participating in the flow are main.
- Final verification is performed by DejaGNU scan directives such as L_objc_msgSend\\\$non_lazy_ptr, so backend output becomes part of the control path.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Header/runtime dependencies named directly in the file: "../objc-obj-c++-shared/TestsuiteObject.h", <iostream>.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Backend-facing integration is explicit through scan directives such as L_objc_msgSend\\\$non_lazy_ptr, which couple the test to emitted assembler or internal dump text.

## Risks
- Scan-based checks validate emitted text such as L_objc_msgSend\\\$non_lazy_ptr; they are strong regression guards but can be brittle if harmless internal naming or formatting changes.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Post-build artifact checks: L_objc_msgSend\\\$non_lazy_ptr.
- Inline expectation counts: dg-final=1.
