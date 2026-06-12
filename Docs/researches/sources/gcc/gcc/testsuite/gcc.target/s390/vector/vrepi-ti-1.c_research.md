# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vrepi-ti-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vrepi-ti-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down Test loading constants which cannot be loaded via VECTOR GENERATE BYTE MASK nor via VECTOR GENERATE MASK but via VECTOR REPLICATE IMMEDIATE.. The concrete callable surface in the file is test_v1ti_via_vrepib, test_v1ti_via_vrepih, test_v1ti_via_vrepif, test_v1ti_via_vrepig. Scenario-shaping compiler options include -O2 -march=z13 -mzarch -fdump-tree-optimized.

## Important APIs/data structures
- Function definitions in the file: test_v1ti_via_vrepib, test_v1ti_via_vrepih, test_v1ti_via_vrepif, test_v1ti_via_vrepig.
- Data-structure surface: typedefs v1ti, v2di, vector-oriented type tokens v1ti, vector_size, v2di.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 4 `return` site(s).
- Final validation is partly delegated to scan directives such as { -0x55555555555555555555555555555556 }, { -0x41024102410241024102410241024103 }, { -0x4102000041020000410200004103 }, { -0x41020000000000004103 }, so DejaGNU performs the last observable check after compilation.
- Dump-file assertions target compiler phases named optimized.
- Named entry points participating directly in this flow are test_v1ti_via_vrepib, test_v1ti_via_vrepih, test_v1ti_via_vrepif, test_v1ti_via_vrepig.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements s390_vx, int128.
- In-source compiler-option dependencies: -O2 -march=z13 -mzarch -fdump-tree-optimized.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially { -0x55555555555555555555555555555556 }, { -0x41024102410241024102410241024103 }, { -0x4102000041020000410200004103 }, { -0x41020000000000004103 }, which couples the testcase to target-specific instruction selection or optimization decisions.
- Attribute handling is part of the contract through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit { -0x55555555555555555555555555555556 }, { -0x41024102410241024102410241024103 }, { -0x4102000041020000410200004103 }, { -0x41020000000000004103 } while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O2 -march=z13 -mzarch -fdump-tree-optimized.
- Effective-target gating: s390_vx, int128.
- Final scan directives recorded in comments: /* { dg-final { check-function-bodies "**" "" "" } } */, /* { dg-final { scan-tree-dump "{ -0x55555555555555555555555555555556 }" "optimized" } } */, /* { dg-final { scan-tree-dump "{ -0x41024102410241024102410241024103 }" "optimized" } } */, /* { dg-final { scan-tree-dump "{ -0x4102000041020000410200004103 }" "optimized" } } */, /* { dg-final { scan-tree-dump "{ -0x41020000000000004103 }" "optimized" } } */.
- Dump-file expectations touch compiler phases named optimized.
