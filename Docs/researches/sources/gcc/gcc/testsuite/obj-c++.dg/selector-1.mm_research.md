# Research: sources/gcc/gcc/testsuite/obj-c++.dg/selector-1.mm

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `selector-1.mm` under `sources/gcc/gcc/testsuite/obj-c++.dg`. DejaGNU drives it as a `compile` case, and the source exists to lock down selector literal parsing, typing, and code generation. The leading file comment frames the intent as: Test whether including C++ keywords such as 'and', 'or', 'not', etc., is allowed inside ObjC selectors (as it must be). The observable contract is the generated backend artifact, captured through assembler or dump scans in `dg-final` directives. The main callable surface visible in this file is + (int)and_eq:(int)arg1 and:(int)arg2, - (int)or_eq:(int)arg1 or:(int)arg3, - (int)not:(int)arg1 xor:(int)arg2.

## Important APIs/data structures
- Objective-C interfaces declared here: Int1.
- Objective-C implementations present in the file: Int1.
- Method signatures that define the ObjC-facing API contract: + (int)and_eq:(int)arg1 and:(int)arg2, - (int)or_eq:(int)arg1 or:(int)arg3, - (int)not:(int)arg1 xor:(int)arg2, - (void)bitand:(char)c1 bitor:(char)c2, - (void)compl:(float)f1 xor_eq:(double)d1, - (void)not_eq.

## Control flow
- Execution flow inside the source is intentionally shallow because the test delegates final validation to dump or assembler scans after compilation.
- Raw control-flow signals in the source include 3 explicit `return` site(s).
- Message-dispatch or declaration flow is centered on + (int)and_eq:(int)arg1 and:(int)arg2, - (int)or_eq:(int)arg1 or:(int)arg3, - (int)not:(int)arg1 xor:(int)arg2, - (void)bitand:(char)c1 bitor:(char)c2, - (void)compl:(float)f1 xor_eq:(double)d1, - (void)not_eq.
- Final verification is performed by DejaGNU scan directives such as \\+\\\[Int1 and_eq:and:\\]|c_Int1__and_eq_and, \\-\\\[Int1 or_eq:or:\\]|i_Int1__or_eq_or, \\-\\\[Int1 not:xor:\\]|i_Int1__not_xor, \\-\\\[Int1 bitand:bitor:\\]|i_Int1__bitand_bitor, \\-\\\[Int1 compl:xor_eq:\\]|i_Int1__compl_xor_eq, \\-\\\[Int1 not_eq\\]|i_Int1__not_eq, so backend output becomes part of the control path.

## Dependencies
- DejaGNU action is `dg-do compile`.
- In-source compiler options shaping the scenario: -Wno-objc-root-class.
- The testcase lives inside the Objective-C++ front-end regression suite, so it also depends on GCC parsing Objective-C++ syntax under the testsuite harness rather than as a standalone program.

## Integration points
- The file integrates with GCC through inline DejaGNU directives, turning this translation unit into a self-describing parser, semantic, codegen, or runtime regression test.
- Backend-facing integration is explicit through scan directives such as \\+\\\[Int1 and_eq:and:\\]|c_Int1__and_eq_and, \\-\\\[Int1 or_eq:or:\\]|i_Int1__or_eq_or, \\-\\\[Int1 not:xor:\\]|i_Int1__not_xor, \\-\\\[Int1 bitand:bitor:\\]|i_Int1__bitand_bitor, \\-\\\[Int1 compl:xor_eq:\\]|i_Int1__compl_xor_eq, \\-\\\[Int1 not_eq\\]|i_Int1__not_eq, which couple the test to emitted assembler or internal dump text.

## Risks
- Scan-based checks validate emitted text such as \\+\\\[Int1 and_eq:and:\\]|c_Int1__and_eq_and, \\-\\\[Int1 or_eq:or:\\]|i_Int1__or_eq_or, \\-\\\[Int1 not:xor:\\]|i_Int1__not_xor, \\-\\\[Int1 bitand:bitor:\\]|i_Int1__bitand_bitor, and 2 more; they are strong regression guards but can be brittle if harmless internal naming or formatting changes.
- Compile-only coverage leaves runtime ABI or execution-edge bugs invisible if the compiler still accepts the file or emits the expected artifact.

## Test/build signals
- Harness mode: `dg-do compile`.
- Compiler options embedded in the testcase: -Wno-objc-root-class.
- Post-build artifact checks: \\+\\\[Int1 and_eq:and:\\]|c_Int1__and_eq_and, \\-\\\[Int1 or_eq:or:\\]|i_Int1__or_eq_or, \\-\\\[Int1 not:xor:\\]|i_Int1__not_xor, \\-\\\[Int1 bitand:bitor:\\]|i_Int1__bitand_bitor, \\-\\\[Int1 compl:xor_eq:\\]|i_Int1__compl_xor_eq, \\-\\\[Int1 not_eq\\]|i_Int1__not_eq.
- Inline expectation counts: dg-final=6.
