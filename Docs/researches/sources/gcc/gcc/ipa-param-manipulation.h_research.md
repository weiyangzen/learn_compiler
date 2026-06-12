# Research: sources/gcc/gcc/ipa-param-manipulation.h

## Purpose
This header defines the data model and public interfaces GCC uses to rewrite function signatures and corresponding call sites during interprocedural transformations, especially IPA-SRA style parameter splitting, cloning, argument removal, and return-value removal. It separates long-lived clone metadata (`ipa_param_adjustments`) from short-lived body-rewrite state (`ipa_param_body_adjustments`) so IPA passes can describe parameter changes cheaply and materialize them later when function bodies and call statements are rewritten.

## Important APIs/data structures
- `enum ipa_param_name_prefix_indices`: identifies synthesized-name prefixes for generated parameters and must stay synchronized with the backing prefix table elsewhere.
- `enum ipa_parm_op`: classifies each new parameter as copied (`IPA_PARAM_OP_COPY`), brand new (`IPA_PARAM_OP_NEW`), or split from an existing aggregate (`IPA_PARAM_OP_SPLIT`).
- `struct ipa_adjusted_param`: core per-parameter transformation record. It carries the resulting type, alias pointer type for split MEM_REF construction, source parameter indices across clone generations, byte offset for splits, naming prefix, storage-order bit, and user scratch bit.
- `class ipa_param_adjustments`: compact summary attached to clone/redirection state. Key methods are `modify_call`, `build_new_function_type`, `adjust_decl`, `get_surviving_params`, `get_updated_indices`, and `get_original_index`.
- `struct ipa_param_body_replacement`: maps an old parameter expression plus unit offset to the replacement declaration inserted into the transformed body.
- `class ipa_param_body_adjustments`: heavy-weight body transformation helper. It owns old/new parameter vectors, replacement tables, dead-SSA tracking, debug remapping maps, synthesized init statements for split constants, and routines such as `modify_formal_parameters`, `modify_gimple_stmt`, `modify_call_stmt`, `modify_expression`, `append_init_stmts`, and `perform_cfun_body_modifications`.
- Utility entry points: `push_function_arg_decls`, `push_function_arg_types`, `ipa_verify_edge_has_no_modifications`, `ipa_edge_modifications_finalize`, and `ipa_release_ssas_in_hash`.

## Control flow
The intended flow is two-stage. An IPA pass first constructs `ipa_adjusted_param` records describing the target signature. Those records are wrapped in `ipa_param_adjustments`, which can immediately retarget caller-side `gcall` nodes through `modify_call` and can also manufacture updated function types/declarations. Later, clone materialization or standalone function rewriting instantiates `ipa_param_body_adjustments`, which initializes old/new formal parameter vectors, registers split replacements, updates the formal parameter chain, rewrites body statements/expressions/calls, synthesizes initialization statements for removed aggregate constants, and remaps dead SSA/debug information before finishing.

The header comments describe an important pass-through split flow: callers may temporarily over-supply split arguments for transitive IPA-SRA chains, while edge-modification bookkeeping remembers which replacements correspond to which original arguments. Final call redirection then trims extraneous split arguments according to the callee’s expected transformed signature.

## Dependencies
- GCC tree and GIMPLE IR types: `tree`, `gcall`, `gimple`, `gimple_seq`, `basic_block`, `SSA_NAME`.
- Callgraph and cloning infrastructure: `cgraph_edge`, `copy_body_data`, `ipa_replace_map`.
- GCC container helpers: `vec`, `auto_vec`, `hash_set`, `hash_map`.
- GCC GC/type metadata: `GTY(())`.
- Tree-inline materialization paths are explicitly supported alongside standalone in-place function rewriting.

## Integration points
- IPA-SRA and other cloning passes produce `ipa_adjusted_param` vectors and rely on `ipa_param_adjustments` to keep call graph clones and call statements coherent.
- Tree inliner / clone materialization uses the constructor taking `copy_body_data`, variable maps, and tree maps so body rewriting stays aligned with cloning remaps.
- Caller-side redirection uses `modify_call`, while callee-side rewriting uses `ipa_param_body_adjustments`.
- Debug info maintenance is integrated through `m_reset_debug_decls`, `m_dead_ssa_debug_equiv`, `m_dead_stmt_debug_equiv`, and `remap_with_debug_expressions`.
- Edge-modification finalization helpers imply a broader pipeline in `ipa-param-modification.c` and related IPA clone redirection code.

## Risks
- The header explicitly supports varargs only through `m_always_copy_start`; incorrect use can desynchronize fixed and variadic arguments.
- Pass-through split handling is intentionally subtle: intermediate calls may contain extra synthesized arguments until later redirection, so consumers that assume calls are always canonical can mis-handle them.
- `base_index`/`prev_clone_index` bookkeeping spans clone generations; stale indices would mis-map formal parameters or replacement lookups.
- Body rewriting mixes parameter deletion, SSA replacement, and debug remapping; omissions here would leave dead SSA references or incorrect debug binds.
- `IPA_PARAM_MAX_INDEX_BITS` caps supported parameter counts; transformations above that boundary are unsupported by design.

## Test/build signals
- The file is a header-only contract with no standalone build target. The strongest signals are successful inclusion by its implementation units and by clone/materialization passes.
- Functional validation should come from GCC tests that exercise IPA-SRA splitting, function cloning, varargs preservation, removal of unused parameters/returns, and debug-info stability after IPA transforms.
- Because the comments call out transitive split chains and inlining interactions, regression coverage should include multi-hop split propagation and cloned/inlined call chains rather than single-function rewrites only.
