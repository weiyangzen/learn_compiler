# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/dfp/dtstsfi-38.c

## Purpose
This file is a GCC testsuite compile-only testcase named `dtstsfi-38.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc/dfp`. DejaGnu runs it as a `compile` case, and the embedded directives define what counts as success. It verifies PowerPC decimal-floating-point significance-test builtin lowering, using a tiny wrapper and a final `dtstsfi` scan to ensure the builtin reaches the expected instruction. The visible callable surface is doTestBCDSignificance. Scenario-shaping compiler options include -mdejagnu-cpu=power9 -mvsx.

## Important APIs/data structures
- Function definitions in the file: doTestBCDSignificance.
- Target-facing builtin or intrinsic entry points: __builtin_dfp_dtstsfi_gt_td.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 1 `if` condition(s), 2 `return` site(s).
- Final validation is partly deferred to testsuite scans such as dtstsfiq, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are doTestBCDSignificance.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile` with effective-target requirements powerpc_vsx.
- In-source compiler-option dependencies: -mdejagnu-cpu=power9 -mvsx.
- Source-level include dependencies: <altivec.h>.
- `<altivec.h>` provides the AltiVec/VSX vector types and overloaded builtin declarations that connect the source-level vector API to target expansion.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially dtstsfiq, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to __builtin_dfp_dtstsfi_gt_td bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- Decimal floating-point cases integrate front-end `_Decimal64` or `_Decimal128` types with hard-DFP support and backend instruction patterns, making type lowering and opcode selection equally important.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit dtstsfiq while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Decimal floating-point tests are sensitive to exact mnemonic availability and hard-DFP configuration, which can make them brittle across backend refactors or target feature renaming.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -mdejagnu-cpu=power9 -mvsx.
- Effective-target gating: powerpc_vsx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "dtstsfiq" } } */.
