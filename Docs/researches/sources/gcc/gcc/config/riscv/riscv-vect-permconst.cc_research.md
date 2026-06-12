# Research: sources/gcc/gcc/config/riscv/riscv-vect-permconst.cc

## Purpose

`riscv-vect-permconst.cc` implements an RTL optimization pass named `vect_permconst` for the RISC-V backend. The pass looks for vector permutation constants loaded from the constant pool and replaces later related loads with arithmetic derived from an earlier loaded constant, specifically by using a `vadd.vi`-style transformation.

The optimization targets cases where two permutation constants differ only by a uniform bias across all elements. Instead of reloading the second constant from memory, the pass reuses the earlier vector register and adds a small immediate offset.

## Important APIs and data structures

### `pass_data_vect_permconst`

Describes the RTL pass metadata:
- pass type: `RTL_PASS`
- name: `"vect_permconst"`
- no extra properties required/provided/destroyed

### `struct vector_permconst_entry`

Hash-table entry that tracks a normalized permutation constant:
- `normalized_vec`: a copied `CONST_VECTOR` normalized so element 0 becomes zero
- `dest`: the register holding the original loaded vector constant
- `insn`: the instruction that defined `dest`
- `bias`: the original bias removed during normalization

This structure is enough to detect a reusable earlier constant and prove its defining register is still live and unchanged.

### `struct const_vector_hasher`

Provides:
- `hash (...)` via `hash_rtx` on the normalized vector
- `equal (...)` by checking mode, element count, and per-element `rtx_equal_p`

The equality routine explicitly avoids relying on pointer identity because the pass copies and normalizes vectors, violating normal RTL structure-sharing expectations inside this localized transform.

### `class vector_permconst : public rtl_opt_pass`

Main pass class with:
- `gate (function *)`: enables the pass only when `TARGET_VECTOR` and `optimize > 0`
- `execute (function *)`
- private `process_bb (basic_block)`
- private `hash_table<const_vector_hasher> *vector_permconst_table`

## Control flow

### 1. Pass gating

The pass runs only when vector support is enabled and optimization is on.

### 2. Per-function traversal

`execute` iterates over every basic block with `FOR_EACH_BB_FN` and calls `process_bb` independently for each block. There is no cross-block analysis.

### 3. Basic-block scan

`process_bb` creates a fresh hash table and walks instructions in block order:
1. Skip non-instructions.
2. Require `single_set (insn)`.
3. Require the destination to be an integer vector mode.
4. Require the source to be a memory load.
5. Require a `REG_EQUAL` note carrying a `CONST_VECTOR`.
6. Require a constant number of vector units.

This narrows the candidate set to constant-pool vector loads with explicit semantic notes.

### 4. Candidate filtering and normalization

For each candidate constant vector:
1. Take the first element as `bias`.
2. Reject negative biases and very large biases (`> 16384 / 8`).
3. For each element, subtract the bias and verify the adjusted value still sign-extends correctly to the inner mode precision.
4. Copy the vector into a new normalized `CONST_VECTOR` whose first element is zero.

The normalization is the key insight: two constants with the same normalized shape differ only by a uniform additive offset.

### 5. Hash lookup and transformation

The normalized vector is looked up in `vector_permconst_table`.

If absent:
- create a new `vector_permconst_entry`
- store normalized vector, destination register, bias, and defining instruction

If present:
1. Compute `adjustment = bias - existing.bias`.
2. Require `adjustment` to fit the immediate range `[-16, 15]`.
3. Verify the earlier destination register was not modified between its defining insn and the current insn using `reg_set_between_p`.
4. If safe, synthesize:
   - duplicate vector of `adjustment`
   - `PLUS` of prior destination and that duplicate
   - `SET` into current destination
5. Emit the new instruction after the old load and delete the original load.
6. Update the table entry to point to the most recent generating instruction and bias.

The pass therefore prefers the most recent matching source for future derivations.

### 6. Table teardown

The table is emptied after each block. The implementation comments note that constructing per-block tables may be more expensive than necessary, but it keeps reasoning local and simple.

## Dependencies

Direct dependencies include:
- GCC RTL/pass infrastructure: `rtl.h`, `tree-pass.h`, `df.h`, `rtl-ssa.h`, `cfgcleanup.h`, `cfgrtl.h`
- instruction metadata: `insn-attr.h`, `insn-opinit.h`, `tm-constrs.h`
- target configuration: `target.h`, `tm.h`, `backend.h`
- hash-table support via `nofree_ptr_hash` and `hash_table`

Core RTL helpers used by the pass:
- `single_set`
- `find_reg_equal_equiv_note`
- `CONST_VECTOR_*` accessors
- `rtvec_alloc`
- `gen_rtx_CONST_VECTOR`
- `find_slot (..., INSERT)`
- `reg_set_between_p`
- `emit_insn_after`
- `delete_insn`

## Integration points

- The pass is built as `riscv-vect-permconst.o`; `config.gcc` includes it in the RISC-V backend object list.
- `config/riscv/t-riscv` contains explicit build rules for `riscv-vect-permconst.o`, confirming it is part of the normal backend build.
- `make_pass_vector_permconst` exposes the pass constructor to GCC's pass-registration plumbing elsewhere in the backend.
- The pass assumes earlier compilation stages preserved accurate `REG_EQUAL` notes for vector constant-pool loads. If those notes disappear, the optimization stops applying.

## Risks

- The pass intentionally violates normal RTL structure-sharing expectations when copying and normalizing vectors. The implementation acknowledges this and compensates in the hash equality logic.
- Optimization is limited to single basic blocks. Equivalent constants across predecessor/successor blocks are ignored.
- It only handles integer vector constants loaded from memory with `REG_EQUAL` notes. Constants synthesized in other ways, or constants without notes, are invisible.
- Bias and adjustment filtering is heuristic. The chosen thresholds avoid unlikely/profitable cases but also exclude some potentially legal transforms.
- Register liveness is validated by `reg_set_between_p` at transform time rather than by invalidating table entries as the scan proceeds. That is simpler but could become compile-time expensive in dense blocks.
- The replacement sequence currently deletes the load after inserting a `SET (dest, PLUS (...))`, but it does not preserve the old `REG_EQUAL` note. The source comments call this out as an open question.

## Test/build signals

- Build-system evidence:
  - `config.gcc` lists `riscv-vect-permconst.o`
  - `config/riscv/t-riscv` has explicit compilation dependencies for this source
- Runtime-enablement evidence:
  - pass gate requires `TARGET_VECTOR` and `optimize > 0`
- Useful regression signals after edits would be:
  - successful rebuild of `riscv-vect-permconst.o`
  - RTL tests showing constant-pool vector loads replaced by vector-add-immediate derivations
  - no regressions in note handling, register liveness, or deleted-insn ordering within basic blocks
