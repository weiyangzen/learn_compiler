# Research: sources/gcc/gcc/testsuite/gcc.target/s390/zvector/vec-overloading-1.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec-overloading-1.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/zvector`. DejaGNU drives it as a `compile target s390*-*-*` case, and the embedded directives define the observable success criteria for this S/390 zVector scenario. It exists to lock down Test whether overloading works as expected.. The concrete callable surface in the file is foo. Scenario-shaping compiler options include -march=z13 -mzarch -mzvector -fdump-tree-original.

## Important APIs/data structures
- Function definitions in the file: foo.
- File-scope objects, fixtures, or test buffers: var_v4si, var_uv4si, var_bv4si, var_v2di, var_uv2di, var_bv2di, var_v2df, intptr, uintptr, dblptr, ull, cintptr, llptr, ullptr, var2_v4si, var2_uv4si.
- Data-structure surface: typedefs v4si, uv4si, vector-oriented type tokens __vector, v4si, uv4si.
- Builtins exercised directly by the testcase: __builtin_s390_vec_scatter_element, __builtin_s390_vec_insert_and_zero, __builtin_s390_vec_promote, __builtin_s390_vscef, __builtin_s390_vsceg, __builtin_s390_vllezf, __builtin_s390_vlvgb_noin, __builtin_s390_vlvgh_noin, __builtin_s390_vlvgf_noin, __builtin_s390_vlvgg_noin, __builtin_s390_vlvgg_dbl_noin.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Final validation is partly delegated to scan directives such as __builtin_s390_vscef, __builtin_s390_vsceg, __builtin_s390_vllezf, __builtin_s390_vlvgb_noin, __builtin_s390_vlvgh_noin, __builtin_s390_vlvgf_noin, and 2 more, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are foo.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile target s390*-*-*` with effective-target requirements none.
- In-source compiler-option dependencies: -march=z13 -mzarch -mzvector -fdump-tree-original.
- The backend contract being exercised is primarily in the S/390 zVector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially __builtin_s390_vscef, __builtin_s390_vsceg, __builtin_s390_vllezf, __builtin_s390_vlvgb_noin, __builtin_s390_vlvgh_noin, __builtin_s390_vlvgf_noin, __builtin_s390_vlvgg_noin, __builtin_s390_vlvgg_dbl_noin, which couples the testcase to target-specific instruction selection or optimization decisions.
- Builtins like __builtin_s390_vec_scatter_element, __builtin_s390_vec_insert_and_zero, __builtin_s390_vec_promote, __builtin_s390_vscef, __builtin_s390_vsceg, __builtin_s390_vllezf, __builtin_s390_vlvgb_noin, __builtin_s390_vlvgh_noin, __builtin_s390_vlvgf_noin, __builtin_s390_vlvgg_noin, and 1 more form the direct bridge between C source and target-specific expand/lower logic.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit __builtin_s390_vscef, __builtin_s390_vsceg, __builtin_s390_vllezf, __builtin_s390_vlvgb_noin, and 4 more while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile target s390*-*-*`.
- In-source build options: -march=z13 -mzarch -mzvector -fdump-tree-original.
- Final scan directives recorded in comments: /* { dg-final { scan-tree-dump-times "__builtin_s390_vscef " 5 "original" } } */, /* { dg-final { scan-tree-dump-times "__builtin_s390_vsceg " 4 "original" } } */, /* { dg-final { scan-tree-dump-times "__builtin_s390_vllezf " 2 "original" } } */, /* { dg-final { scan-tree-dump-times "__builtin_s390_vlvgb_noin " 2 "original" } } */, /* { dg-final { scan-tree-dump-times "__builtin_s390_vlvgh_noin " 2 "original" } } */, /* { dg-final { scan-tree-dump-times "__builtin_s390_vlvgf_noin " 4 "original" } } */, and 2 more.
