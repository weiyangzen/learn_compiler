# Research: sources/gcc/gcc/testsuite/gcc.target/powerpc/extswsli-2.c

## Purpose
This file is a GCC testsuite compile-only testcase named `extswsli-2.c` under `sources/gcc/gcc/testsuite/gcc.target/powerpc`. DejaGnu runs it as a `compile target powerpc*-*-* && lp64` case, and the embedded directives define what counts as success. It pins code generation for sign-extend-and-shift style instruction selection, using small arithmetic wrappers and assembler scans as the main oracle. The visible callable surface is func1, func2. Scenario-shaping compiler options include -mdejagnu-cpu=power9 -O2.

## Important APIs/data structures
- Function definitions in the file: func1, func2.

## Control flow
- The source keeps control flow small and explicit so optimizer and backend effects are easy to attribute to one loop, branch pattern, or wrapper function.
- Observable flow-shaping constructs in the raw source include 2 `if` condition(s), 2 `return` site(s).
- Final validation is partly deferred to testsuite scans such as extswsli\\., lwz, lwa, sldi, sldi\\., extsw, so the last stage of control flow happens in DejaGnu rather than inside the testcase.
- Named function entry points participating directly in this flow are func1, func2.

## Dependencies
- DejaGnu action and target gating come from `dg-do compile target powerpc*-*-* && lp64` with effective-target requirements powerpc_p9modulo_ok.
- In-source compiler-option dependencies: -mdejagnu-cpu=power9 -O2.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGnu directives, so compiler diagnostics, assembler fragments, dump contents, object size, or runtime aborts become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially extswsli\\., lwz, lwa, sldi, sldi\\., extsw, which couples the testcase to PowerPC instruction selection, addressing, or vectorizer behavior.

## Risks
- Artifact scans validate representation more than semantics; the compiler could still emit extswsli\\., lwz, lwa, sldi, and 2 more while missing unrelated correctness or performance issues.
- Most coverage here is compile-time only, so runtime ABI, exception, or data-corruption bugs can remain invisible if the emitted text still matches the expected shape.

## Test/build signals
- Primary harness mode: `dg-do compile target powerpc*-*-* && lp64`.
- In-source build options: -mdejagnu-cpu=power9 -O2.
- Effective-target gating: powerpc_p9modulo_ok.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler "extswsli\\. " } } */, /* { dg-final { scan-assembler "lwz " } } */, /* { dg-final { scan-assembler-not "lwa " } } */, /* { dg-final { scan-assembler-not "sldi " } } */, /* { dg-final { scan-assembler-not "sldi\\. " } } */, /* { dg-final { scan-assembler-not "extsw " } } */.
