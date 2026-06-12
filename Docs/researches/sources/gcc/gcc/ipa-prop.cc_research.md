# Research: sources/gcc/gcc/ipa-prop.cc

## Purpose
- Implements GCC's interprocedural parameter/property analysis and transformation support for IPA-CP, indirect inlining, and devirtualization.
- Builds per-function and per-edge summaries describing parameter usage, jump functions, aggregate contents, value ranges, indirect-call provenance, and return value ranges.
- Applies IPCP transformation summaries back onto GIMPLE by rewriting eligible loads and attaching parameter range information after clone materialization.
- Serializes and deserializes all of that state for LTO/WPA.

## Important APIs/data structures
- Global summaries and caches:
  `ipa_node_params_sum`, `ipa_edge_args_sum`, `ipcp_transformation_sum`, `ipa_return_value_sum`, `ipa_vr_hash_table`, and `function_insertion_hook_holder`.
- `ipa_cst_ref_desc` tracks ownership and duplication of address-taken constant references embedded in constant jump functions so callgraph edge cloning/removal can adjust refcounts safely.
- `ipa_vr_ggc_hash_traits` plus `ipa_get_value_range` deduplicate equivalent `ipa_vr` instances, making range facts shareable across jump functions and summaries.
- Summary initialization and lifecycle functions:
  `ipa_check_create_edge_args`, `ipa_free_all_edge_args`, `ipa_free_all_node_params`, `ipcp_transformation_initialize`, `ipcp_free_transformation_sum`, `ipa_register_cgraph_hooks`, `ipa_free_all_structures_after_ipa_cp`, and `ipa_free_all_structures_after_iinln`.
- Parameter setup and dumping helpers:
  `count_formal_params`, `ipa_populate_param_decls`, `ipa_initialize_node_params`, `ipa_dump_param`, `ipa_print_constant_value`, `ipa_dump_jump_function`, `ipa_print_node_params`, and `ipa_print_all_params`.
- Jump-function construction helpers:
  `ipa_set_jf_unknown`, `ipa_set_jf_cst_copy`, `ipa_convert_prop_cst_jf`, `ipa_set_jf_constant`, `ipa_set_jf_simple_pass_through`, `ipa_set_jf_unary_pass_through`, `ipa_set_jf_arith_pass_through`, `ipa_set_ancestor_jf`, and `ipa_set_jfunc_vr`.
- Aggregate/load analysis helpers:
  `ipa_load_from_parm_agg`, `load_from_unmodified_param_or_agg`, `unadjusted_ptr_and_unit_offset`, `determine_known_aggregate_parts`, and `ipa_find_agg_cst_from_*`.
- Call analysis helpers:
  `compute_complex_assign_jump_func`, `compute_complex_ancestor_jump_func`, `ipa_compute_jump_functions_for_edge`, `ipa_compute_jump_functions_for_bb`, `ipa_analyze_indirect_call_uses`, `ipa_analyze_virtual_call_uses`, and `ipa_analyze_call_uses`.
- Function-pointer-in-record tracking:
  `note_fnptr_in_record`, `ipa_single_noted_fnptr_in_record`, `ipa_dump_noted_record_fnptrs`, and `ipa_free_noted_fnptr_calls`.
- Dominator walkers:
  `analysis_dom_walker` drives summary generation over function bodies, and `ipcp_modif_dom_walker` drives post-analysis aggregate-constant rewriting.
- Transformation and query APIs:
  `ipa_set_node_agg_value_chain`, `ipcp_get_aggregate_const`, `ipcp_get_parm_bits`, `ipcp_update_vr`, and `ipcp_transform_function`.
- LTO streaming:
  `ipa_write_jump_function`, `ipa_read_jump_function`, `ipa_write_indirect_edge_info`, `ipa_read_indirect_edge_info`, `ipa_write_node_info`, `ipa_read_node_info`, `ipa_prop_write_jump_functions`, `ipa_prop_read_jump_functions`, `ipcp_write_transformation_summaries`, and `ipcp_read_transformation_summaries`.
- Equivalence and return-range support:
  `ipa_record_return_value_range`, `ipa_return_value_range`, `ipa_agg_jump_functions_equivalent_p`, and `ipa_jump_functions_equivalent_p`.

## Control flow
- Top-level analysis begins in `ipa_analyze_node`.
  It creates summaries if needed, skips functions disabled by per-function options or by the parameter-index encoding limit, pushes the function context, computes dominators, initializes parameter descriptors, computes controlled uses, groups callgraph edges by basic block, enables ranger, and walks dominator order with `analysis_dom_walker`.
- `analysis_dom_walker::before_dom_children` performs two coupled tasks for each block:
  `ipa_analyze_params_uses_in_bb` records parameter uses and indirect/polymorphic-call evidence, then `ipa_compute_jump_functions_for_bb` derives jump functions for every outgoing direct or indirect call edge in that block.
- Per-edge jump-function computation in `ipa_compute_jump_functions_for_edge` follows a layered strategy:
  infer value ranges first, then attempt constant actuals, simple pass-through formals, more complex assignment/phi-based pass-through or ancestor patterns, and finally aggregate-part summaries. Callback attributes can synthesize callback edges whose argument summaries are cloned from the original call.
- Indirect and virtual call analysis adds another path:
  `ipa_analyze_indirect_call_uses` recognizes function pointer parameters, aggregate-loaded function pointers, and member-pointer call patterns; `ipa_analyze_virtual_call_uses` records OBJ_TYPE_REF-based polymorphic call provenance and dynamic-type stability.
- Static initializer analysis is separate:
  `ipa_analyze_var_static_initializer` scans record constructors for stored function addresses and records unique field-to-function mappings for later indirect-call reasoning.
- Callgraph mutation handling is explicit.
  Summary `duplicate` hooks copy node, edge, and transformation summaries when nodes/edges are cloned. `ipa_edge_args_sum_t::remove` and `ipa_propagate_indirect_call_infos` clean up or forward summary information when edges disappear or calls are inlined/specialized.
- LTO streaming is symmetric.
  Write-side code emits node parameter data, edge jump functions, indirect-call metadata, return ranges, and noted function pointers. Read-side code reconstructs the same structures only for prevailing or otherwise relevant nodes/edges.
- IPCP transformation starts in `ipcp_transform_function`.
  It fetches the transformation summary, optionally remaps parameter indices after clone adjustments, updates SSA/ranger information through `ipcp_update_vr`, then walks the dominator tree with `ipcp_modif_dom_walker` to replace qualifying aggregate loads with propagated constants. It prunes killed aggregate entries and cleans EH / unreachable CFG state afterward.
- Return-range handling is orthogonal.
  `ipa_record_return_value_range` stores deduplicated range summaries per function, and `ipa_return_value_range` queries them through alias resolution for downstream consumers.

## Dependencies
- Includes a broad slice of GCC middle-end infrastructure:
  tree/GIMPLE IR, SSA, ranger/value-range support, cgraph/symtab, inlining utilities, clone metadata, alias analysis, dominance walking, IPA-CP, function summaries, and LTO streamers.
- Relies on `ipa-prop.h` for all public data shapes and on neighboring IPA components such as `ipa-cp.h`, `ipa-fnsummary.h`, `ipa-utils.h`, and `tree-inline.h`.
- Uses callgraph indirect-info classes (`cgraph_simple_indirect_info`, `cgraph_polymorphic_indirect_info`) and callback attribute helpers to connect formal-parameter analysis with call target discovery.
- Depends on GCC garbage collection and pools through `GTY`, `ggc_alloc_*`, `ggc_free`, `hash_table<...>::create_ggc`, and `object_allocator`.

## Integration points
- IPA-CP is the main consumer:
  it relies on node/edge summaries to infer constants, aggregate values, and value ranges, then feeds `ipcp_transformation` back into `ipcp_transform_function`.
- Indirect inlining and devirtualization consume jump functions, polymorphic contexts, recorded function-pointer stores, and indirect-edge metadata to refine callees or turn indirect calls direct.
- Inliner/callgraph cloning integrates via the summary duplication hooks, reference-description cloning, and post-inlining propagation helpers.
- LTO/WPA integrates through the jump-function and IPCP transformation sections, allowing analysis results to survive partitioning and be reconstituted later.
- Debug and diagnostics infrastructure integrates through the dump routines, which expose parameter descriptors, jump functions, value ranges, and noted record-stored function pointers.

## Risks
- The implementation maintains several parallel representations of the same semantic fact: scalar constants, aggregate constants, polymorphic contexts, and value ranges. Keeping them coherent through cloning, inlining, and remapping is error-prone.
- Constant jump functions carrying address references have subtle lifetime rules. `ipa_cst_ref_desc` duplication/removal logic must stay aligned with callgraph cloning semantics or reference counts and recorded address uses can desynchronize.
- Pattern matching for member-pointer calls, ancestor adjustments, aggregate loads, and type-preserving pass-through depends on exact GIMPLE shapes and alias-analysis results. Small IR-shape changes can silently reduce optimization coverage.
- The parameter-index encoding limit is hard. Functions with too many formals are skipped rather than partially summarized, which is safe but creates optimization cliffs.
- LTO read/write formats are manually synchronized across many fields and variants. Any schema drift between streamer code and in-memory structs would break deserialization or produce misinterpreted summaries.
- Value-range propagation updates both range info and pointer alignment metadata; incorrect remapping or overconfident range facts could mislead later optimizations.

## Test/build signals
- This file is compile-sensitive: it touches many GCC subsystems, so API drift in cgraph, ranger, LTO, or IPA-CP typically shows up as build failures quickly.
- Checking builds provide strong runtime signals through many `gcc_assert` and `gcc_checking_assert` guards around jump-function typing, parameter indices, clone expectations, and streamer invariants.
- IPA regression suites for constant propagation, indirect inlining, devirtualization, and clone materialization are the best functional signal because they exercise the analysis and transformation paths together.
- LTO round-trip tests are especially important here because the file owns serialization for jump functions, indirect-edge metadata, transformation summaries, and return ranges.
- Dump-file inspection (`ipa_print_*`, `ipa_dump_jump_function`, return-range dumps) is a practical debugging signal when optimization behavior changes without obvious compile-time failures.
