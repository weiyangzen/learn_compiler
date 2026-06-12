# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/dfp-td-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `dfp-td-2.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target powerpc*-*-linux* && powerpc_fprs` case, and the embedded directives define what counts as success. It exercises PowerPC decimal floating-point builtins directly and treats exact instruction selection as the regression oracle, especially for hard-DFP lowering and call avoidance. The visible callable surface is func1, func2, func3. Scenario-shaping compiler options include -std=gnu99 -O1 -mdejagnu-cpu=power6.

## Important APIs/data structures
- Function definitions in the file: func1, func2, func3.
- Target-facing builtin or intrinsic entry points: __builtin_fabsd128.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 3 `return` site(s).
- Final validation is partly deferred to testsuite scans such as fneg, fabs, fnabs, fmr, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are func1, func2, func3.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target powerpc*-*-linux* && powerpc_fprs` with effective-target requirements dfp.
- In-source compiler-option dependencies: -std=gnu99 -O1 -mdejagnu-cpu=power6.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially fneg, fabs, fnabs, fmr, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to __builtin_fabsd128 bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.
- Decimal floating-point cases integrate front-end `_Decimal64` or `_Decimal128` types with hard-DFP support and backend instruction patterns, making type lowering and opcode selection equally important.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit fneg, fabs, fnabs, fmr while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Decimal floating-point tests are sensitive to exact mnemonic availability and hard-DFP configuration, which can make them brittle across backend refactors or target feature renaming.

## Test/build signals
- Primary harness mode: `dg-do compile target powerpc*-*-linux* && powerpc_fprs`.
- In-source build options: -std=gnu99 -O1 -mdejagnu-cpu=power6.
- Effective-target gating: dfp.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "fneg" 1 } } */, /* { dg-final { scan-assembler-times "fabs" 1 } } */, /* { dg-final { scan-assembler-times "fnabs" 1 } } */, /* { dg-final { scan-assembler-times "fmr" 0 } } */.
