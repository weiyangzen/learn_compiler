# Research: sources/gcc/gcc/tree-vectorizer.h

## Purpose
This header is the central interface and shared data-model definition for GCC's tree vectorizer. It declares the enums, metadata classes, SLP graph structures, loop/basic-block vectorization state containers, cost-model abstractions, utility inlines, and a very large extern API surface used across the vectorizer implementation files.

## Important APIs/Data Structures
- Core classification enums:
  - `vect_var_kind`, `operation_type`, `dr_alignment_support`, `peeling_support`
  - `vect_def_type`, `vect_induction_op_type`, `vect_reduction_type`
  - `vect_memory_access_type`, `stmt_vec_info_type`, `slp_instance_kind`
  - `vect_partial_vector_style`, `vect_relevant`, `slp_vect_type`, `vec_load_store_type`
- Shared vectorization state:
  - `class vec_info_shared`: owns analyzed data references, loop nest context, and dependence relations shared across analyses.
  - `class vec_info`: common base for loop and BB vectorization state, including statement maps, SLP instances, base alignments, grouped stores, chosen vector modes, block region membership, and insertion helpers.
- Statement/data-reference metadata:
  - `class dr_vec_info`: per-data-reference alignment, offset, grouping, and safety metadata.
  - `class _stmt_vec_info`: the main per-statement record, tracking vectorizability, chosen vector type, def/use classification, pattern relations, reduction info, interleaving-chain membership, mask preferences, gather/scatter properties, and precision narrowing opportunities.
- SLP structures:
  - `struct _slp_tree`: SLP DAG node holding scalar stmts, scalar operands, child edges, lane/load permutations, vector defs, per-node operation kind, gather/scatter state, and cached discovery failures.
  - `class _slp_instance`: root object for one SLP packing opportunity, including root tree, loads, reductions, and cost vectors.
- Partial-vector and reduction helpers:
  - `struct rgroup_controls`, `struct vec_loop_masks`, `typedef vec_loop_lens`
  - `class vect_reduc_info_s`
  - `struct vect_reusable_accumulator`
- Costing:
  - `struct stmt_info_for_cost`
  - `class vector_costs`
- Utility/access macros and inlines:
  - `STMT_VINFO_*`, `DR_GROUP_*`, `SLP_INSTANCE_*`, `SLP_TREE_*`
  - helpers such as `nested_in_vect_loop_p`, `vect_phi_initial_value`, `vect_use_mask_type_p`, `vect_orig_stmt`, `get_later_stmt`, `vect_stmt_to_vectorize`, `vect_pow2`.
- Extern API surface:
  - loop analysis/transformation entry points such as `vect_analyze_loop`, `vect_transform_loop`, `vectorize_loops`
  - statement analysis and transform helpers like `vect_analyze_stmt`, `vect_transform_stmt`, `vect_get_vec_defs`
  - data-reference, alignment, masking, reduction, SLP, and type-selection utilities spread across the subsystem.

## Control Flow
This is a declarative header rather than an algorithmic implementation file, but it defines the state transitions the rest of the subsystem follows.

Vectorization begins by creating a `vec_info_shared` plus a specialized `vec_info` (`loop_vec_info` or `bb_vec_info`, declared later in the file). Statements in the region are wrapped in `_stmt_vec_info` records; data references gain companion `dr_vec_info` objects; and optional SLP opportunities form `_slp_tree` and `_slp_instance` graphs.

Analysis phases fill in fields such as `def_type`, `vectype`, `relevant`, `slp_type`, alignment metadata, reduction descriptors, and memory access kinds. Transformation phases then consult those fields via the macros and helper accessors to emit vector loads, stores, permutations, masks, reductions, and epilogues.

Costing flows through `vector_costs`, which records prologue/body/epilogue costs and later compares alternative vectorization strategies. Partial-vector control generation flows through `rgroup_controls`, `vec_loop_masks`, and the mask/length helper APIs declared near the bottom of the file.

## Dependencies
- Includes vectorizer-adjacent GCC interfaces: `tree-data-ref.h`, `tree-hash-traits.h`, `target.h`, `internal-fn.h`, `tree-ssa-operands.h`, `gimple-match.h`, and `dominance.h`.
- Assumes a large amount of surrounding GCC infrastructure: `tree`, `gimple`, loops, SSA, dominance, internal functions, vector modes, and hash/vec container types.
- Many declarations are designed to be implemented across multiple source files, so the header is a cross-module contract rather than a self-contained component.

## Integration Points
- This header is the common contract shared by `tree-vectorizer.cc` and the specialized implementation files referenced there.
- It exposes the data structures through which loop vectorization, loop-aware SLP, standalone BB SLP, and vectorizer-specific data-reference analysis communicate.
- The target back end integrates through vector modes, internal functions, alignment support, and the `vector_costs` abstraction.
- GCC diagnostics and optimization dumps integrate through `vect_location`, `dump_stmt_cost`, and location-bearing structures like `_slp_instance::location()`.

## Risks
- The file is a very wide contract surface. Small layout or semantic changes in `_stmt_vec_info`, `_slp_tree`, or `vec_info` can affect many implementation files at once.
- Heavy use of macros such as `STMT_VINFO_*` and `SLP_TREE_*` improves call-site brevity but weakens encapsulation and makes invariants easy to violate.
- Several comments acknowledge design debt, such as inconsistent ownership of `bbs` in `vec_info`; these are maintenance hazards when extending the subsystem.
- Partial-vector control, reductions, and gather/scatter support all carry subtle target-dependent invariants. This header centralizes the metadata, so stale or incompletely initialized fields can cause miscompilations rather than obvious crashes.

## Test/Build Signals
- Because the header defines most vectorizer types, compile failures across the vectorizer subsystem are an immediate signal when contracts drift.
- Inline assertions like the ones behind some accessor macros and `vector_costs` getters provide checking-build validation.
- Behavioral signals are indirect: GCC vectorizer regression tests, target-specific codegen diffs, SLP tests, reduction tests, and masked/partial-vector tests all depend on the metadata defined here remaining coherent.
