# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/dfp-builtin-1.c

## Purpose
This file is a GCC testsuite compile-only testcase named `dfp-builtin-1.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target powerpc*-*-linux*` case, and the embedded directives define what counts as success. It exercises PowerPC decimal floating-point builtins directly and treats exact instruction selection as the regression oracle, especially for hard-DFP lowering and call avoidance. The visible callable surface is do_dedpd_0, do_dedpd_1, do_dedpd_2, do_dedpd_3, do_enbcd_0, do_enbcd_1, do_xex, do_iex, do_scli_1, do_scli_10, do_scri_1, do_scri_10. Scenario-shaping compiler options include -mdejagnu-cpu=power7 -O2.

## Important APIs/data structures
- Function definitions in the file: do_dedpd_0, do_dedpd_1, do_dedpd_2, do_dedpd_3, do_enbcd_0, do_enbcd_1, do_xex, do_iex, do_scli_1, do_scli_10, do_scri_1, do_scri_10.
- Target-facing builtin or intrinsic entry points: __builtin_ddedpd, __builtin_denbcd, __builtin_dxex, __builtin_diex, __builtin_dscli, __builtin_dscri.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 12 `return` site(s).
- Final validation is partly deferred to testsuite scans such as ddedpd, denbcd, dxex, diex, dscli, dscri, and 10 more, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are do_dedpd_0, do_dedpd_1, do_dedpd_2, do_dedpd_3, do_enbcd_0, do_enbcd_1, do_xex, do_iex, do_scli_1, do_scli_10, do_scri_1, do_scri_10.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target powerpc*-*-linux*` with effective-target requirements hard_dfp.
- In-source compiler-option dependencies: -mdejagnu-cpu=power7 -O2.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially ddedpd, denbcd, dxex, diex, dscli, dscri, std, ld, and 8 more, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to __builtin_ddedpd, __builtin_denbcd, __builtin_dxex, __builtin_diex, __builtin_dscli, __builtin_dscri bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- Decimal floating-point cases integrate front-end `_Decimal64` or `_Decimal128` types with hard-DFP support and backend instruction patterns, making type lowering and opcode selection equally important.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit ddedpd, denbcd, dxex, diex, and 12 more while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Decimal floating-point tests are sensitive to exact mnemonic availability and hard-DFP configuration, which can make them brittle across backend refactors or target feature renaming.

## Test/build signals
- Primary harness mode: `dg-do compile target powerpc*-*-linux*`.
- In-source build options: -mdejagnu-cpu=power7 -O2.
- Effective-target gating: hard_dfp.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "ddedpd " 4 } } */, /* { dg-final { scan-assembler-times "denbcd " 2 } } */, /* { dg-final { scan-assembler-times "dxex " 1 } } */, /* { dg-final { scan-assembler-times "diex " 1 } } */, /* { dg-final { scan-assembler-times "dscli " 2 } } */, /* { dg-final { scan-assembler-times "dscri " 2 } } */, and 10 more.
