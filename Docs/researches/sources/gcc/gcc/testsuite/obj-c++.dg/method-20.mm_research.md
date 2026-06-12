# Research: sources/gcc/gcc/testsuite/obj-c++.dg/method-20.mm

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `method-20.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down Objective-C method typing, dispatch naming, and selector-related code generation. The leading file comment frames the intent as: Test if context-sensitive "in", "out", "byref", etc., qualifiers can be used as method selectors. The observable contract is the generated backend artifact, captured through assembler or dump scans in `dg-final` directives. The main callable surface visible in this file is - (void)insertNewButtonImage:(Foo *)newButtonImage in:(Foo *)buttonCell, + (oneway void)oneway:(int)i2 byref:(int)i3 out:(float)f4 bycopy:(float)f5.

## Important APIs/data structures
- Objective-C interfaces declared here: Foo.
- Objective-C implementations present in the file: Foo.
- Method signatures that define the ObjC-facing API contract: - (void)insertNewButtonImage:(Foo *)newButtonImage in:(Foo *)buttonCell, + (oneway void)oneway:(int)i2 byref:(int)i3 out:(float)f4 bycopy:(float)f5.

## Control flow
- Execution flow inside the source is intentionally shallow because the test delegates final validation to dump or assembler scans after compilation.
- Message-dispatch or declaration flow is centered on - (void)insertNewButtonImage:(Foo *)newButtonImage in:(Foo *)buttonCell, + (oneway void)oneway:(int)i2 byref:(int)i3 out:(float)f4 bycopy:(float)f5.
- Final verification is performed by DejaGNU scan directives such as insertNewButtonImage:in:, oneway:byref:out:bycopy:, so backend output becomes part of the control path.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -Wno-objc-root-class.
- The testcase lives inside the Objective-C++ method/selector coverage, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Backend-facing integration is explicit through scan directives such as insertNewButtonImage:in:, oneway:byref:out:bycopy:, which couple the test to emitted assembler or internal dump text.

## Risks
- Scan-based checks validate emitted text such as insertNewButtonImage:in:, oneway:byref:out:bycopy:; they are strong regression guards but can be brittle if harmless internal naming or formatting changes.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -Wno-objc-root-class.
- Post-build artifact checks: insertNewButtonImage:in:, oneway:byref:out:bycopy:.
- Inline expectation counts: dg-final=2.
