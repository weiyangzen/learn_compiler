# Research: sources/gcc/gcc/testsuite/obj-c++.dg/stubify-2.mm

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `stubify-2.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile target *-*-darwin*` case, and the source exists to lock down stub generation or fix-and-continue style Objective-C++ support. The leading file comment frames the intent as: All calls must be properly stubified. The observable contract is the generated backend artifact, captured through assembler or dump scans in `dg-final` directives. The main callable surface visible in this file is - (Document *) window, - (Document *) class, - (Document *) close.

## Important APIs/data structures
- Objective-C interfaces declared here: Document.
- Objective-C implementations present in the file: Document.
- Method signatures that define the ObjC-facing API contract: - (Document *) window, - (Document *) class, - (Document *) close, - (void)willEndCloseSheet:(void *)sheet returnCode:(int)returnCode contextInfo:(void *)contextInfo.
- Supporting language-level data structures and names: C/C++ aggregate/class names objc_object, typedef aliases id.
- File-scope fixtures or globals that feed the testcase: x.
- Key Objective-C++ constructs exercised directly: C++ class declarations.

## Control flow
- Execution flow inside the source is intentionally shallow because the test delegates final validation to dump or assembler scans after compilation.
- Raw control-flow signals in the source include 5 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on - (Document *) window, - (Document *) class, - (Document *) close, - (void)willEndCloseSheet:(void *)sheet returnCode:(int)returnCode contextInfo:(void *)contextInfo.
- Final verification is performed by DejaGNU scan directives such as (bl|call)[ \t]+_objc_msgSend\n, (bl|call)[ \t]+L_objc_msgSend\$stub\n, (bl|call)[ \t]+_Z7bogoniciii\n, (bl|call)[ \t]+L__Z7bogoniciii\$stub\n, \$non_lazy_ptr, symbol_ref.*"objc_msgSend", so backend output becomes part of the control path.

## Dependencies
- DejaGNU action is `dg-do compile target *-*-darwin*`.
- Effective-target requirements: ilp32.
- In-source compiler options shaping the scenario: -mdynamic-no-pic -fdump-rtl-jump -mmacosx-version-min=10.4 -msymbol-stubs, -Wno-objc-root-class.
- Conditional skip or expected-failure gates: /* { dg-skip-if "" { *-*-* } { "-fgnu-runtime" } { "" } } */.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Backend-facing integration is explicit through scan directives such as (bl|call)[ \t]+_objc_msgSend\n, (bl|call)[ \t]+L_objc_msgSend\$stub\n, (bl|call)[ \t]+_Z7bogoniciii\n, (bl|call)[ \t]+L__Z7bogoniciii\$stub\n, \$non_lazy_ptr, symbol_ref.*"objc_msgSend", which couple the test to emitted assembler or internal dump text.

## Risks
- Scan-based checks validate emitted text such as (bl|call)[ \t]+_objc_msgSend\n, (bl|call)[ \t]+L_objc_msgSend\$stub\n, (bl|call)[ \t]+_Z7bogoniciii\n, (bl|call)[ \t]+L__Z7bogoniciii\$stub\n, and 2 more; they are strong regression guards but can be brittle if harmless internal naming or formatting changes.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile target *-*-darwin*`.
- Compiler options embedded in the testcase: -mdynamic-no-pic -fdump-rtl-jump -mmacosx-version-min=10.4 -msymbol-stubs, -Wno-objc-root-class.
- Effective-target gates: ilp32.
- Post-build artifact checks: (bl|call)[ \t]+_objc_msgSend\n, (bl|call)[ \t]+L_objc_msgSend\$stub\n, (bl|call)[ \t]+_Z7bogoniciii\n, (bl|call)[ \t]+L__Z7bogoniciii\$stub\n, \$non_lazy_ptr, symbol_ref.*"objc_msgSend".
- Inline expectation counts: dg-final=6.
