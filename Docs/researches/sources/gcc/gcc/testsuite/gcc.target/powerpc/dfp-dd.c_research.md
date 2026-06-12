# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/dfp-dd.c

## Purpose
This file is a GCC testsuite compile-only testcase named `dfp-dd.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target powerpc*-*-linux*` case, and the embedded directives define what counts as success. It exercises PowerPC decimal floating-point builtins directly and treats exact instruction selection as the regression oracle, especially for hard-DFP lowering and call avoidance. The visible callable surface is add, div, mul, sub, eq, ne, lt, le, gt, ge, ddsi, dddi, and 2 more. Scenario-shaping compiler options include -std=gnu99 -mdejagnu-cpu=power6.

## Important APIs/data structures
- Function definitions in the file: add, div, mul, sub, eq, ne, lt, le, gt, ge, ddsi, dddi, sidd, didd.
- External symbols referenced or redeclared: c, result, si, di.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Final validation is partly deferred to testsuite scans such as dadd, ddiv, dmul, dsub, dcmpu, dctfix, and 2 more, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are add, div, mul, sub, eq, ne, lt, le, gt, ge, ddsi, dddi, and 2 more.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target powerpc*-*-linux*` with effective-target requirements hard_dfp.
- In-source compiler-option dependencies: -std=gnu99 -mdejagnu-cpu=power6.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially dadd, ddiv, dmul, dsub, dcmpu, dctfix, drintn, dcffixq, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Decimal floating-point cases integrate front-end `_Decimal64` or `_Decimal128` types with hard-DFP support and backend instruction patterns, making type lowering and opcode selection equally important.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit dadd, ddiv, dmul, dsub, and 4 more while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.
- Decimal floating-point tests are sensitive to exact mnemonic availability and hard-DFP configuration, which can make them brittle across backend refactors or target feature renaming.

## Test/build signals
- Primary harness mode: `dg-do compile target powerpc*-*-linux*`.
- In-source build options: -std=gnu99 -mdejagnu-cpu=power6.
- Effective-target gating: hard_dfp.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "dadd" } } */, /* { dg-final { scan-assembler "ddiv" } } */, /* { dg-final { scan-assembler "dmul" } } */, /* { dg-final { scan-assembler "dsub" } } */, /* { dg-final { scan-assembler-times "dcmpu" 6 } } */, /* { dg-final { scan-assembler-times "dctfix" 2 } } */, and 2 more.
