# Research: sources/gcc/gcc/tree-data-ref.h

## Purpose

`tree-data-ref.h` is the public contract for GCC's tree-level data-reference and dependence framework. It defines the canonical representations used to describe a memory access, the alias/runtime-check metadata wrapped around those accesses, and the dependence-relation objects that downstream loop optimizers consume. The header also exposes the collection, analysis, runtime-check, and cleanup APIs implemented in `tree-data-ref.cc`.

## Important APIs and Data Structures

- `innermost_loop_behavior` describes a reference in the normalized form `base_address + offset + init + step * iteration`, plus alignment metadata. This is the central low-level abstraction for stride, misalignment, and vectorization reasoning.
- `indices` captures the symbolic base object and the per-dimension access functions (`access_fns`) for array refs, record-field selection, and pointer-based synthetic dimensions. The `unconstrained_base` flag marks cases where the base object does not safely represent the whole underlying object.
- `data_reference` is the main per-access record. It ties a `gimple *stmt` and `tree ref` to read/write classification, conditionality, alias info, innermost-loop behavior, primary indices, and lazily-built alternate indices for fallback dependence comparison.
- The macro layer (`DR_STMT`, `DR_REF`, `DR_BASE_OBJECT`, `DR_ACCESS_FN`, `DR_STEP`, `DR_BASE_ALIGNMENT`, etc.) is not just convenience. It defines how clients are expected to treat the structure as a semi-opaque record while still allowing performance-friendly field access in analysis code.
- `dr_with_seg_len` packages a `data_reference` as a contiguous accessed segment, with `seg_len`, `access_size`, and aggregate alignment. This structure exists specifically to support merged runtime alias checks.
- `dr_with_seg_len_pair_t` extends that packaging to a pair and carries dependence-class flags. Its constructor derives initial `RAW`, `WAR`, or `WAW` classification from the underlying references and can mark reordered cases as `ARBITRARY`.
- `data_dependence_direction`, `conflict_function`, `subscript`, and `data_dependence_relation` define the dependence model:
  - `subscript` stores the paired access functions for one dimension and the per-dimension conflict/distance information.
  - `data_dependence_relation` stores the two references, the tri-state `are_dependent` result (`NULL_TREE`, `chrec_known`, `chrec_dont_know`), optional runtime-independence objects, the loop nest, classic direction/distance vectors, and flags such as `reversed_p`, `affine_p`, `self_reference_p`, and `could_be_independent_p`.
- Exported analysis APIs include `compute_data_dependences_for_loop`, `find_data_references_in_stmt`, `find_data_references_in_loop`, `create_data_ref`, `initialize_data_dependence_relation`, `compute_affine_dependence`, `compute_all_dependences`, and runtime-check helpers like `runtime_alias_check_p` and `create_runtime_alias_checks`.
- Exported utility APIs include `dr_alignment`, `get_base_for_alignment`, `dr_may_alias_p`, `dr_equal_offsets_p`, `data_ref_compare_tree`, `dr_direction_indicator`, `dr_zero_step_indicator`, and `dr_known_forward_stride_p`.
- Inline helpers encode important semantic queries:
  - `same_data_refs_base_objects` and `same_data_refs` compare normalized access identity.
  - `known_dependences_p` checks whether any relation remains unknown.
  - `dependence_level` and `ddr_dependence_level` summarize loop-carried depth from distance vectors.
  - `adjacent_dr_p` recognizes unit-stride adjacent accesses.
  - The `lambda_vector` and `lambda_matrix` helpers support distance/direction-vector manipulation.

## Control Flow

- As a header, `tree-data-ref.h` does not execute runtime control flow, but it defines the intended analysis pipeline.
- The exposed workflow starts with discovery APIs (`find_data_references_in_stmt`, `find_data_references_in_bb`, `find_data_references_in_loop`, `create_data_ref`) that produce `data_reference` objects.
- Clients then build pairwise relations with `initialize_data_dependence_relation` and refine them through `compute_affine_dependence` or `compute_all_dependences`.
- Loop-oriented clients typically use the single entry point `compute_data_dependences_for_loop`, which packages loop-nest finding, reference collection, and relation construction.
- If compile-time results need runtime refinement, the next stage flows through `runtime_alias_check_p`, `prune_runtime_alias_test_list`, and `create_runtime_alias_checks`.
- Cleanup completes the lifecycle with `free_data_ref`, `free_data_refs`, `free_dependence_relation`, and `free_dependence_relations`.

## Dependencies

- The header depends directly on `graphds.h`, `tree-chrec.h`, and `opt-problem.h`, reflecting that the analysis is built on graph/vector containers, chains-of-recurrence expressions, and result objects that can carry optimization failure details.
- It assumes the surrounding GCC IR universe: `tree`, `gimple`, `loop`, `edge`, `basic_block`, `ptr_info_def`, `dump_flags_t`, `poly_int64`, and `poly_uint64` are all external foundational types.
- The inline helpers rely on GCC-wide facilities such as `operand_equal_p`, `eq_evolutions_p`, `ggc_cleared_vec_alloc`, `gcd`, and tree sizing/alignment utilities.

## Integration Points

- Loop optimization passes consume this header as the stable interface to memory-dependence analysis.
- Vectorization and loop-versioning logic specifically integrate with the runtime-check segment abstractions and the stride/alignment helpers.
- Debugging and dump clients integrate through the declared `debug_*` and `dump_*` functions for both references and dependence relations.
- The header is also an integration point for memory ownership conventions: callers receive heap/GC-backed structures and are explicitly responsible for invoking the corresponding `free_*` helpers.

## Risks

- Much of the interface is macro-based and field-oriented rather than strongly encapsulated. That keeps the code fast and conventional for GCC internals, but it means callers can accidentally depend on representation details.
- Several structures encode conservative “unknown” states (`chrec_dont_know`, `NOT_KNOWN`, `unconstrained_base`, `could_be_independent_p`). Clients that ignore those states risk unsound transformations.
- The dependence model assumes a well-defined notion of loop nesting and affine access comparability. Consumers must not treat the existence of a `data_dependence_relation` as proof that the relation is fully analyzable.
- The runtime alias-check flag set is subtle; merged segment pairs can stop representing a clean single RAW/WAR/WAW ordering, which is why the interface carries `ARBITRARY`, `SWAPPED`, and `MIXED_STEPS`.

## Test/Build Signals

- The header exposes the debug and dump surface explicitly (`debug_ddrs`, `dump_data_reference`, `dump_data_dependence_relations`, `debug_data_dependence_relation`, etc.), which is a strong signal that dump-based validation is part of the intended workflow.
- Many inline helpers embed semantic expectations that will be exercised naturally by consumers, while some allocate through GCC GC helpers (`ggc_cleared_vec_alloc`) or obstacks (`lambda_matrix_new`), signaling that these types are expected to live inside normal compiler memory-management regimes.
- The declarations returning `opt_result` mark APIs that are expected to propagate precise analysis/legalization failures rather than collapsing everything into booleans.
