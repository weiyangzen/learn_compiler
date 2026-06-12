# Research: sources/gcc/gcc/tree-ssa-sccvn.h

## Purpose
This header defines the public data model and entrypoints for GCC's SSA SCCVN machinery. It describes how scalar expressions, memory references, PHIs, constants, and SSA names are represented for value numbering, and it exposes the lookup, insertion, simplification, and RPO-based driver interfaces used by the implementation and by other tree-SSA optimization passes.

## Important APIs/Data Structures
- `VN_TOP`: exported lattice top marker for unknown values.
- `vn_pval`: a predicated-value chain that associates alternate expression results with sets of dominating blocks.
- `vn_nary_op_s` / `vn_nary_op_t`: canonical representation for non-memory expressions. It stores opcode, operand count, type, value id, cached hash, and either a single result or predicated result list.
- `vn_phi_s` / `vn_phi_t`: value-numbering form for PHI nodes, including block identity, controlling comparison operands, result, and argument vector.
- `vn_reference_op_s`: normalized component of an address/reference computation, including tree code, alias/dependence metadata, offset, align encoding, and up to three tree operands.
- `vn_reference_s` / `vn_reference_t`: canonical memory reference record, including `vuse`, alias sets, offset/size range, operand vector, result, and `result_vdef`.
- `vn_constant_s`: canonical constant entry with `value_id`, cached hash, and the constant tree.
- `vn_avail`: per-value availability chain used by RPO value numbering to track where a leader SSA name is available in dominance order.
- `vn_ssa_aux`: per-SSA lattice state storing the name, current value number, synthesized expression sequence for insertion, availability chain, unique value id, and visitation/insertion flags.
- Hash/equality helpers and utility entrypoints:
  - `vn_hash_type`
  - `vn_hash_constant_with_type`
  - `vn_constant_eq_with_type`
  - `vn_nary_op_compute_hash`
  - `vn_reference_compute_hash`
  - `vn_nary_op_eq`
  - `vn_reference_eq`
- Lookup/insertion APIs:
  - `vn_nary_op_lookup_stmt`
  - `vn_nary_op_lookup_pieces`
  - `vn_nary_op_insert_pieces`
  - `vn_reference_operands_for_lookup`
  - `vn_reference_lookup_pieces`
  - `vn_reference_lookup`
  - `vn_reference_lookup_call`
  - `vn_reference_insert_pieces`
- Driver and lifecycle APIs:
  - `do_rpo_vn`
  - `run_rpo_vn`
  - `eliminate_with_rpo_vn`
  - `free_rpo_vn`
  - `scc_vn_restore_ssa_info`
- Integration hooks:
  - `VN_INFO`
  - `has_VN_INFO`
  - `vn_get_expr_for`
  - `vn_valueize`
  - `vn_context_bb`

## Control Flow
1. Clients classify statements with `vn_get_stmt_kind`, then build or extract canonical forms for n-ary operations, references, PHIs, or constants.
2. Lookup paths use hash/equality helpers plus specialized operand extraction (`vn_reference_operands_for_lookup`, `init_vn_nary_op_from_stmt`) to search existing canonical entries.
3. Misses can allocate or insert canonical entries through the `*_insert_pieces` functions, assigning stable `value_id`s and results.
4. SSA names carry side metadata in `vn_ssa_aux`; RPO VN uses `vn_avail` chains to model dominance-local availability without storing a full lattice per basic block.
5. `do_rpo_vn` and the PRE-oriented wrappers drive the pass-level analysis and elimination phases, using `vn_valueize` and `vn_context_bb` as contextual hooks during rewriting.

## Dependencies
- GCC tree and GIMPLE core types: `tree`, `gimple`, `gassign`, `gcall`, `basic_block`, `edge`.
- Alias and memory-analysis infrastructure through `ao_ref`, alias sets, `poly_int64`, and reference operand decomposition.
- Obstack allocation for variable-length VN records such as `vn_nary_op_t`.
- Tree comparison/type-compatibility logic through `expressions_equal_p` and `types_compatible_p` assumptions embedded in the inline helpers.

## Integration Points
- Consumed by the SCCVN implementation in `tree-ssa-sccvn.cc`, which is explicitly referenced in the file header comment.
- Shared with PRE and related tree-SSA optimizations through the exported RPO VN interfaces.
- Exposes enough structure for other passes to valueize SSA names, query expression representatives, and reason about canonical memory/reference identities.
- `vn_valueize` and `vn_context_bb` make the header part of a broader rewrite/value-propagation contract rather than a purely internal data declaration file.

## Risks
- The header exposes many concrete structs rather than opaque handles, so implementation changes can ripple widely across SCCVN clients.
- Flexible-array style records (`op[1]`, `phiargs[1]`) rely on correct manual sizing, making allocation bugs or length mismatches high impact.
- Equality and hashing intentionally encode GCC-specific notions of type compatibility and reference identity; any mismatch between helpers and implementation semantics can silently corrupt VN reuse.
- `value_id_constant_p` depends on a signedness convention for `unsigned int` value ids cast to `int`, which is compact but non-obvious and easy to misuse.
- Predicated values and deferred insertion state in `vn_ssa_aux` imply nontrivial control-sensitive behavior that callers must preserve carefully.

## Test/Build Signals
- This header is a compile-time contract for SCCVN and RPO VN; breakage here would surface broadly in tree-SSA build failures.
- The presence of PRE-specific entrypoints (`run_rpo_vn`, `eliminate_with_rpo_vn`) indicates direct exercise by redundancy-elimination pipelines, not just the main SCCVN pass.
- Debug/inspection support such as `print_vn_reference_ops` suggests runtime dumps are expected when validating canonicalization and lookup behavior.
- Inline helpers for hashing, type comparison, and reference alignment encode semantics that should be covered indirectly by GCC regression tests for value numbering, PRE, and memory optimization correctness.
