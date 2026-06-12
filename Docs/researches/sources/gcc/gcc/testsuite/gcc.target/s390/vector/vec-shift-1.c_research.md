# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-shift-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec-shift-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down S/390 vector coverage for the `vec-shift-1` scenario. The concrete callable surface in the file is shift_left_by_scalar, shift_right_by_scalar, shift_left_by_vector, shift_right_by_vector. Scenario-shaping compiler options include -O3 -mzarch -march=z13.

## Important APIs/data structures
- Function definitions in the file: shift_left_by_scalar, shift_right_by_scalar, shift_left_by_vector, shift_right_by_vector.
- File-scope objects, fixtures, or test buffers: g_uvqi0, g_vqi0, g_uvhi0, g_vhi0, g_uvsi0, g_vsi0, g_uvdi0, g_vdi0.
- Data-structure surface: typedefs v16qi, uv16qi, v8hi, uv8hi, v4si, uv4si, v2di, uv2di, vector-oriented type tokens vector_size, v16qi, uv16qi, v8hi, uv8hi, v4si, uv4si, v2di, uv2di.
- GCC attributes participating in semantics or code generation: vector_size.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Final validation is partly delegated to scan directives such as veslb, veslh, veslf, veslg, vesrab, vesrah, and 18 more, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are shift_left_by_scalar, shift_right_by_scalar, shift_left_by_vector, shift_right_by_vector.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13.
- Attribute parsing or optimization decisions depend on GCC honoring: vector_size.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially veslb, veslh, veslf, veslg, vesrab, vesrah, vesraf, vesrag, and 16 more, which couples the testcase to target-specific instruction selection or optimization decisions.
- Attribute handling is part of the contract through vector_size.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit veslb, veslh, veslf, veslg, and 20 more while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -O3 -mzarch -march=z13.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-times "veslb" 2 } } */, /* { dg-final { scan-assembler-times "veslh" 2 } } */, /* { dg-final { scan-assembler-times "veslf" 2 } } */, /* { dg-final { scan-assembler-times "veslg" 2 } } */, /* { dg-final { scan-assembler-times "vesrab" 1 } } */, /* { dg-final { scan-assembler-times "vesrah" 1 } } */, and 18 more.
