# Research: sources/gcc/gcc/testsuite/gcc.target/s390/vector/vec-expand-replicate.c

## Purpose
This file is a GCC testsuite compile-and-scan testcase named `vec-expand-replicate.c` under `sources/gcc/gcc/testsuite/gcc.target/s390/vector`. DejaGNU drives it as a `compile` case, and the embedded directives define the observable success criteria for this S/390 vector scenario. It exists to lock down Check that the vectorize_vec_perm_const expander correctly deals with replication. Extracted from spec "nab".. The concrete callable surface in the file is xfm_xyz, add_he2o3transformmol. Scenario-shaping compiler options include -O3 -mzarch -march=z13 -fvect-cost-model=unlimited.

## Important APIs/data structures
- Function definitions in the file: xfm_xyz, add_he2o3transformmol.
- File-scope objects, fixtures, or test buffers: xfm_xyz_oxyz4, add_he2o3transformmol_mol, add_he2o3transformmol_res, add_he2o3transformmol_r, add_he2o3transformmol_ap, add_he2o3transformmol_xyz.
- Data-structure surface: typedefs POINT_T, MATRIX_T, a_pos, r_atoms, s_residues, MOLECULE_T, named aggregates strand_t.

## Control flow
- The file keeps control flow shallow so one backend or vectorizer transformation dominates the observable result.
- Raw source flow-shaping constructs include 9 `for` loop(s).
- Final validation is partly delegated to scan directives such as vperm, so DejaGNU performs the last observable check after compilation.
- Named entry points participating directly in this flow are xfm_xyz, add_he2o3transformmol.

## Dependencies
- DejaGNU action and target gating come from `dg-do compile` with effective-target requirements none.
- In-source compiler-option dependencies: -O3 -mzarch -march=z13 -fvect-cost-model=unlimited.
- The backend contract being exercised is primarily in the S/390 vector pipeline, so the test depends on that target's instruction selection, builtins, or ABI rules remaining stable enough for the embedded checks.

## Integration points
- The file integrates with the GCC testsuite through embedded DejaGNU directives, so compiler diagnostics, dump scans, assembler fragments, or runtime behavior become the pass/fail interface.
- Its strongest integration point is backend artifact checking, especially vperm, which couples the testcase to target-specific instruction selection or optimization decisions.

## Risks
- Artifact scans validate representation more than full semantics; the compiler could still emit vperm while missing nearby correctness or profitability issues.
- Compile-only coverage is intentionally narrow, so runtime ABI, aliasing, or data-dependent bugs can remain invisible if the emitted pattern still matches.

## Test/build signals
- Primary harness mode: `dg-do compile`.
- In-source build options: -O3 -mzarch -march=z13 -fvect-cost-model=unlimited.
- Final scan directives recorded in comments: /* { dg-final { scan-assembler-not "vperm" } } */.
