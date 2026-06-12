# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/extend-divide-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `extend-divide-2.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target powerpc*-*-linux* && lp64` case, and the embedded directives define what counts as success. It focuses on integer divide lowering for specific PowerPC instructions or widening patterns, so a small arithmetic kernel is enough to expose backend combine choices. The visible callable surface is div_de, div_deu. Scenario-shaping compiler options include -mdejagnu-cpu=power7 -O2.

## Important APIs/data structures
- Function definitions in the file: div_de, div_deu.
- Target-facing builtin or intrinsic entry points: __builtin_divde, __builtin_divdeu.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 2 `return` site(s).
- Final validation is partly deferred to testsuite scans such as divde, divdeu, bl __builtin, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are div_de, div_deu.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target powerpc*-*-linux* && lp64` with effective-target requirements powerpc_vsx.
- In-source compiler-option dependencies: -mdejagnu-cpu=power7 -O2.
- Conditional skip or expected-failure filters: { powerpc*-*-darwin*.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially divde, divdeu, bl __builtin, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.
- Source calls to __builtin_divde, __builtin_divdeu bridge front-end overload resolution to PowerPC builtin expansion and machine description patterns.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit divde, divdeu, bl __builtin while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.

## Test/build signals
- Primary harness mode: `dg-do compile target powerpc*-*-linux* && lp64`.
- In-source build options: -mdejagnu-cpu=power7 -O2.
- Effective-target gating: powerpc_vsx.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "divde " 1 } } */, /* { dg-final { scan-assembler-times "divdeu " 1 } } */, /* { dg-final { scan-assembler-not "bl __builtin" } } */.
