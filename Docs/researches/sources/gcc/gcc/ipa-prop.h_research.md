# Research: sources/gcc/gcc/ipa-prop.h

## Purpose
- Declares the shared interprocedural-parameter propagation contract used by GCC IPA passes, especially IPA-CP and indirect inlining.
- Defines the summary objects attached to callgraph nodes and edges so analyses can describe how actual arguments relate to caller formals, aggregate contents, and inferred value ranges.
- Exposes the public entry points for analysis, serialization, transformation, dumping, and cleanup implemented in `ipa-prop.cc` and consumed by other IPA components.

## Important APIs/data structures
- `jump_func_type` classifies jump functions as `IPA_JF_UNKNOWN`, `IPA_JF_CONST`, `IPA_JF_PASS_THROUGH`, `IPA_JF_LOAD_AGG`, and `IPA_JF_ANCESTOR`.
- Jump-function payload structs:
  `ipa_constant_data`, `ipa_pass_through_data`, `ipa_load_agg_data`, `ipa_ancestor_jf_data`, `ipa_agg_jf_item`, and `ipa_agg_jump_function`.
  Together they model constant actuals, parameter pass-through, aggregate loads, and ancestor-pointer adjustments.
- `ipa_argagg_value` and `ipa_argagg_value_list` represent sorted aggregate constant facts keyed by original parameter index, byte offset, and by-value/by-reference mode.
- `ipa_vr` is the header-level abstraction for shared value-range facts. It hides `vrange_storage`, supports equality, LTO streaming, and dumping, and is referenced from jump functions and IPCP transformation summaries.
- `ipa_jump_func` is the central per-actual-argument summary object:
  it stores aggregate subfacts, an optional shared `ipa_vr *`, a jump-function kind, and the matching union payload.
- Inline accessors such as `ipa_get_jf_constant`, `ipa_get_jf_pass_through_formal_id`, `ipa_get_jf_ancestor_offset`, and `ipa_set_jf_pass_through_refdesc_decremented` are the primary safe API for reading and mutating encoded jump-function state.
- `ipa_auto_call_arg_values` and `ipa_call_arg_values` bundle per-call known scalar constants, polymorphic contexts, aggregate constants, and value ranges for propagation and target resolution.
- `ipa_param_descriptor` records per-formal properties:
  declaration/type, controlled-use count, move cost, used flags, indirect/polymorphic call flags, and whether the parameter is only load-dereferenced.
- `ipa_node_params` is the main per-function summary:
  parameter descriptors, IPA-CP lattices, clone metadata, known specialization constants/contexts, and analysis/versioning flags.
- `ipa_func_body_info`, `ipa_bb_info`, and `ipa_param_aa_status` are transient analysis-side structures for per-basic-block call edges and alias/modification state.
- `ipcp_transformation` stores post-analysis specialization data used during clone materialization and function rewriting:
  aggregate replacement constants, parameter value ranges, and an optional UID-to-index map.
- `ipa_edge_args` is the per-call summary holding `jump_functions` and optional `polymorphic_call_contexts`.
- Summary container types:
  `ipa_node_params_t`, `ipa_edge_args_sum_t`, and `ipcp_transformation_t` wrap GCC `function_summary` / `call_summary` infrastructure and provide duplication hooks.
- Key exported globals:
  `ipa_node_params_sum`, `ipa_edge_args_sum`, and `ipcp_transformation_sum`.
- Key exported operations:
  `ipa_analyze_node`, `ipa_analyze_var_static_initializer`, `ipa_propagate_indirect_call_infos`, `ipa_make_edge_direct_to_target`, `ipa_load_from_parm_agg`, `ipcp_transform_function`, `ipa_prop_write_jump_functions`, `ipa_prop_read_jump_functions`, `ipcp_write_transformation_summaries`, `ipcp_read_transformation_summaries`, and `ipa_jump_functions_equivalent_p`.

## Control flow
- This header itself has almost no executable flow; its role is to define the data model and inline accessors used throughout the IPA pipeline.
- The intended lifecycle exposed by the declarations is:
  create node/edge summaries, analyze functions and edges, propagate or duplicate summaries as the callgraph changes, serialize/deserialize them for LTO, then apply IPCP transformations during clone materialization.
- Inline helpers enforce representation invariants with `gcc_checking_assert`, so misuse of a jump-function variant fails early in checking builds.
- The header also makes clear that aggregate constants and value ranges survive across phases and may need index remapping after parameter adjustments.

## Dependencies
- Depends heavily on GCC middle-end types such as `tree`, `gimple`, `cgraph_node`, `cgraph_edge`, `value_range`, `vrange_storage`, and `ipa_polymorphic_call_context`.
- Uses GCC GC-aware containers and annotations:
  `vec<...>`, `auto_vec`, `array_slice`, `GTY`, `function_summary`, and `call_summary`.
- Pulls in IPCP-specific support types declared elsewhere, including `ipcp_param_lattices`, `ipcp_value`, `ipcp_value_source`, and `ipcp_agg_lattice`.
- Serialization APIs rely on `lto_input_block`, `output_block`, and `data_in`, which are implemented outside this header.

## Integration points
- IPA-CP consumes `ipa_node_params`, `ipa_edge_args`, `ipcp_transformation`, aggregate facts, and value ranges to decide specialization candidates and later rewrite functions.
- Indirect inlining and devirtualization consume jump functions, aggregate summaries, and `ipa_polymorphic_call_context` to discover direct call targets or constrain candidate sets.
- LTO/WPA pipelines use the declared read/write entry points plus `ipa_vr` streamers to persist summaries across partitions.
- Clone/inlining machinery integrates through the summary duplication hooks and the parameter remapping logic in `ipcp_transformation`.
- Debugging and dump infrastructure integrates through the declared `ipa_print_*`, `ipa_dump_*`, and `ipa_debug_noted_record_fnptrs` interfaces.

## Risks
- The file defines a compact but delicate schema: many unions and inline accessors assume the `type`/`jftype` tag is correct, so stale or partially updated state can easily corrupt interpretation.
- Parameter indices are fundamental across all summaries, yet clone materialization and SRA can reorder or remove parameters. The comments already warn that remapping is required after parameter modification.
- `IPA_PROP_ARG_INDEX_LIMIT_BITS` hard-limits encodable parameter indices. Large functions beyond that bound are intentionally excluded from full analysis.
- Several flags have phase-specific meaning, such as `agg_preserved`, `killed`, or `refdesc_decremented`; misuse outside their intended phase could produce subtle lifetime or propagation bugs.
- The contract is tightly coupled to GCC GC and LTO streaming layouts. Structural changes here require synchronized implementation changes in serialization and duplication code.

## Test/build signals
- Compilation is the first signal: template, GTY, summary, and inline-accessor mismatches would fail quickly because this header is widely included by IPA code.
- Checking builds provide stronger validation via `gcc_checking_assert` on jump-function variant access and parameter/type assumptions.
- LTO round-trip tests are important because many declarations exist specifically to support streaming and reconstruction of summaries.
- IPA-CP, indirect inlining, and devirtualization regression tests are the practical functional signal that these declarations still match the implementation and surrounding passes.
