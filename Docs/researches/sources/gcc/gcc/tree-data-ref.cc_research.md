# Research: sources/gcc/gcc/tree-data-ref.cc

## Purpose

`tree-data-ref.cc` is GCC's implementation of tree-level memory-reference discovery and loop dependence analysis. It turns GIMPLE memory accesses into `data_reference` objects, decides whether pairs of accesses may alias, computes affine dependence information for loop transforms, and synthesizes runtime alias checks when compile-time disambiguation is insufficient. This file is the operational core behind loop vectorization, loop distribution, and other passes that need a precise model of memory access ordering.

## Important APIs and Data Structures

- `create_data_ref(edge nest, loop_p loop, tree memref, gimple *stmt, bool is_read, bool is_conditional_in_stmt)` constructs a `data_reference` from a concrete memory expression, populating innermost-loop behavior, index access functions, and alias metadata.
- `dr_analyze_innermost(...)` computes the normalized `(base_address, offset, init, step)` model plus alignment and misalignment facts for a memory reference. It is the key normalization step that later alias and dependence code relies on.
- `dr_may_alias_p(const data_reference *, const data_reference *, loop *)` is the main compile-time filter. It uses offset overlap checks, dependence cliques, pointer-based alias queries, and classic ref-based alias predicates to reject impossible dependences early.
- `initialize_data_dependence_relation(...)`, `compute_affine_dependence(...)`, and `compute_all_dependences(...)` build and refine `data_dependence_relation` objects. These routines move from “may alias” to subscript-level dependence modeling with distance and direction vectors.
- `find_data_references_in_stmt`, `find_data_references_in_bb`, `find_data_references_in_loop`, and `compute_data_dependences_for_loop` form the loop-wide orchestration layer. They scan GIMPLE, collect `data_reference` instances, validate loop shape, and compute pairwise relations.
- `runtime_alias_check_p`, `prune_runtime_alias_test_list`, and `create_runtime_alias_checks` implement the runtime-versioning side. They decide whether versioning is legal, merge compatible checks, and emit boolean conditions that prove non-overlap at runtime.
- Important local data structures include:
  - `data_ref_loc`, a lightweight record produced while scanning statements.
  - `dr_with_seg_len` and `dr_with_seg_len_pair_t`, which package data references as accessed segments and annotate dependence class flags (`RAW`, `WAR`, `WAW`, `ARBITRARY`, `MIXED_STEPS`).
  - `conflict_function` and `subscript`, which hold subscript-level overlap descriptions and per-dimension distances.
  - The file-local `dependence_stats` counters, used for `TDF_STATS` dump output.

## Control Flow

- Statement scanning starts in `get_references_in_stmt`. It classifies GIMPLE operations, rejects opaque clobbering calls/asm, recognizes special internal functions such as masked load/store, and records each readable or writable memory reference together with whether the access is conditional within the statement.
- `find_data_references_in_stmt` converts those raw references into `data_reference` objects by calling `create_data_ref`. `find_data_references_in_bb` and `find_data_references_in_loop` lift that logic to basic blocks and dominance-ordered loop bodies.
- `create_data_ref` drives three analyses in sequence:
  - `dr_analyze_innermost` computes normalized address evolution and alignment information.
  - `dr_analyze_indices` derives access functions for array subscripts, record fields, complex real/imag components, and some pointer-evolution cases.
  - `dr_analyze_alias` attaches available SSA pointer info.
- `compute_data_dependences_for_loop` is the high-level loop entry point. It clears stats, verifies the loop nest shape with `find_loop_nest`, gathers data references, and calls `compute_all_dependences`.
- `compute_all_dependences` iterates over relevant pairs, creates an initial `data_dependence_relation`, and if a loop nest exists, refines it with `compute_affine_dependence`.
- `initialize_data_dependence_relation` first short-circuits truly independent references using `dr_may_alias_p`. Otherwise it tries to match comparable access-function sequences between the two references, optionally falling back to alternate indices built from artificial `MEM_REF`s. Successful initialization produces per-subscript records and marks the relation affine-capable.
- `compute_affine_dependence` checks that all access functions are affine or invariant, then invokes the subscript dependence machinery. If the access functions are too complex, it conservatively marks the relation as `chrec_dont_know`.
- When static proof is insufficient but versioning is viable, the runtime alias path packages references as segments, merges equivalent or compatible checks, chooses optimized forms such as index-based checks or `IFN_CHECK_*_PTRS`, and otherwise falls back to address-range overlap tests.

## Dependencies

- The file depends directly on the public contracts in `tree-data-ref.h`, especially `data_reference`, `data_dependence_relation`, `subscript`, and the many accessor macros.
- It also depends on tree-SSA loop infrastructure concepts that are visible through its calls and includes: scalar evolution (`analyze_scalar_evolution`, `instantiate_scev`, `simple_iv`), loop structure (`loop`, `loop_preheader_edge`, `get_loop_body_in_dom_order`), alias APIs (`refs_may_alias_p`, `ptr_derefs_may_alias_p`, alias sets), range queries (`get_range_query`), and internal function helpers for optimized alias checks.
- `tree-dfa` concepts are indirectly important because this file consumes normalized tree/GIMPLE memory expressions and SSA-based facts. The coupling is conceptual rather than via direct calls into `tree-dfa.cc`.
- Dump infrastructure is a first-class dependency: many paths emit `TDF_DETAILS`, `TDF_STATS`, or `MSG_NOTE` output and several debug entry points are defined here.

## Integration Points

- Loop transforms call `compute_data_dependences_for_loop` when they need a full dependence graph for a single, well-nested loop tree.
- Passes that only need collection can use `find_data_references_in_stmt`, `find_data_references_in_bb`, or `find_data_references_in_loop`.
- Runtime-versioning code consumes `runtime_alias_check_p`, `prune_runtime_alias_test_list`, and `create_runtime_alias_checks` to guard transformed loops with dynamically-evaluated non-overlap predicates.
- Consumers that need per-reference properties rely on helper APIs such as `dr_alignment`, `get_base_for_alignment`, `dr_equal_offsets_p`, `dr_direction_indicator`, `dr_zero_step_indicator`, and `dr_known_forward_stride_p`.
- Memory management is manual at this layer; callers are expected to release results through `free_data_ref`, `free_data_refs`, `free_dependence_relation`, and `free_dependence_relations`.

## Risks

- Many hard cases degrade to `chrec_dont_know`: non-affine access functions, poorly-structured loop nests, opaque calls/asm, reverse storage order, and partially analyzable component chains. This protects correctness but can block profitable optimization.
- The alias model has several conservative escape hatches around unconstrained pointer bases, union accesses, disabled strict aliasing, and SSA-containing handled components. These cases intentionally bias toward “may alias.”
- Runtime alias-check synthesis is legality-sensitive. It explicitly refuses size-optimized mode, outer-loop versioning, and differing address spaces, so clients must be prepared for rejection.
- The file contains subtle normalization logic around `MEM_REF` base evolution, offset splitting, access-size alignment, and segment merging. Mistakes here would misclassify dependence distances or emit unsound runtime checks.
- Several routines assume well-formed tree shapes and use `gcc_assert`/`gcc_unreachable`. Unexpected IR shapes are treated as compiler bugs rather than recoverable input cases.

## Test/Build Signals

- The strongest built-in signals are the abundant `dump_file` diagnostics and `TDF_STATS` counters. They expose the number of dependence tests, how many were classified, and which specialized strategies were selected.
- `opt_result::failure_at` is used in key legality checks such as innermost-reference analysis and runtime alias-versioning support; those messages are direct observability points for regression tests or dump-based validation.
- `gcc_assert`, `gcc_checking_assert`, and `gcc_unreachable` indicate invariants that debug/checking builds are expected to enforce.
- There are no standalone tests in this file, but its behavior is shaped to support dump-driven validation: debug printers for data references, dependence relations, and distance/direction vectors make it feasible to verify analysis results through compiler dumps.
