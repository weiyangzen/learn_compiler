# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/dfp-builtin-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `dfp-builtin-2.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target powerpc*-*-linux*` case, and the embedded directives define what counts as success. It exercises PowerPC decimal floating-point builtins directly and treats exact instruction selection as the regression oracle, especially for hard-DFP lowering and call avoidance. The visible callable surface is do_dedpdq_0, do_dedpdq_1, do_dedpdq_2, do_dedpdq_3, do_enbcdq_0, do_enbcdq_1, do_xexq, do_iexq, do_scliq_1, do_scliq_10, do_scriq_1, do_scriq_10. Scenario-shaping compiler options include -mdejagnu-cpu=power7 -O2.

## Important APIs/data structures
- Function definitions in the file: do_dedpdq_0, do_dedpdq_1, do_dedpdq_2, do_dedpdq_3, do_enbcdq_0, do_enbcdq_1, do_xexq, do_iexq, do_scliq_1, do_scliq_10, do_scriq_1, do_scriq_10.
- Target-facing builtin or intrinsic entry points: __builtin_ddedpdq, __builtin_denbcdq, __builtin_dxexq, __builtin_diexq, __builtin_dscliq, __builtin_dscriq.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 12 `return` site(s).
- Final validation is partly deferred to testsuite scans such as ddedpdq, denbcdq, dxexq, diexq, dscliq, dscriq, and 5 more, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are do_dedpdq_0, do_dedpdq_1, do_dedpdq_2, do_dedpdq_3, do_enbcdq_0, do_enbcdq_1, do_xexq, do_iexq, do_scliq_1, do_scliq_10, do_scriq_1, do_scriq_10.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target powerpc*-*-linux*` with effective-target requirements hard_dfp.
- In-source compiler-option dependencies: -mdejagnu-cpu=power7 -O2.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially ddedpdq, denbcdq, dxexq, diexq, dscliq, dscriq, bl __builtin, dctqpq, and 3 more, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to __builtin_ddedpdq, __builtin_denbcdq, __builtin_dxexq, __builtin_diexq, __builtin_dscliq, __builtin_dscriq bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- Decimal floating-point cases integrate front-end `_Decimal64` or `_Decimal128` types with hard-DFP support and backend instruction patterns, making type lowering and opcode selection equally important.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit ddedpdq, denbcdq, dxexq, diexq, and 7 more while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Decimal floating-point tests are sensitive to exact mnemonic availability and hard-DFP configuration, which can make them brittle across backend refactors or target feature renaming.

## Test/build signals
- Primary harness mode: `dg-do compile target powerpc*-*-linux*`.
- In-source build options: -mdejagnu-cpu=power7 -O2.
- Effective-target gating: hard_dfp.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "ddedpdq " 4 } } */, /* { dg-final { scan-assembler-times "denbcdq " 2 } } */, /* { dg-final { scan-assembler-times "dxexq " 1 } } */, /* { dg-final { scan-assembler-times "diexq " 1 } } */, /* { dg-final { scan-assembler-times "dscliq " 2 } } */, /* { dg-final { scan-assembler-times "dscriq " 2 } } */, and 5 more.
