# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-11.mm

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `method-11.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C method typing, dispatch naming, and selector-related code generation. The leading file comment frames the intent as: Check if class references (generated for the NeXT runtime) are appropriately folded. This test is safe to run on all targets. The observable contract is the generated backend artifact, captured through assembler or dump scans in `dg-final` directives. The main callable surface visible in this file is foo.

## Important APIs/data structures
- C/C++ function entry points or helpers: foo.
- Supporting language-level data structures and names: typedef aliases ObjectTypedef1, ObjectTypedef2, ObjectTypedef3.
- Key Objective-C++ constructs exercised directly: compatibility aliases.
- External API surface pulled in by `#include`: "../objc-obj-c++-shared/TestsuiteObject.h".

## Control flow
- Execution flow inside the source is intentionally shallow because the test delegates final validation to dump or assembler scans after compilation.
- Named C/C++ helpers participating in the flow are foo.
- Final verification is performed by DejaGNU scan directives such as _OBJC_ClassRefs_0, _OBJC_ClassRef_TestsuiteObject, _OBJC_ClassRefs_1, _OBJC_ClassRef_ObjectTypedef, _OBJC_ClassRef_ObjectAlias, so backend output becomes part of the control path.

## Dependencies
- DejaGNU action is `dg-do compile`.
- Conditional skip or expected-failure gates: /* { dg-skip-if "" { *-*-* } { "-fgnu-runtime" } { "" } } */.
- Header/runtime dependencies named directly in the file: "../objc-obj-c++-shared/TestsuiteObject.h".
- The testcase lives inside the Objective-C++ method/selector coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Backend-facing integration is explicit through scan directives such as _OBJC_ClassRefs_0, _OBJC_ClassRef_TestsuiteObject, _OBJC_ClassRefs_1, _OBJC_ClassRef_ObjectTypedef, _OBJC_ClassRef_ObjectAlias, which couple the test to emitted assembler or internal dump text.

## Risks
- Scan-based checks validate emitted text such as _OBJC_ClassRefs_0, _OBJC_ClassRef_TestsuiteObject, _OBJC_ClassRefs_1, _OBJC_ClassRef_ObjectTypedef, and 1 more; they are strong regression guards but can be brittle if harmless internal naming or formatting changes.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Post-build artifact checks: _OBJC_ClassRefs_0, _OBJC_ClassRef_TestsuiteObject, _OBJC_ClassRefs_1, _OBJC_ClassRef_ObjectTypedef, _OBJC_ClassRef_ObjectAlias.
- Inline expectation counts: dg-final=5.
