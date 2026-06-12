# Research: sources/gcc/gcc/cgraphclones.cc

## Purpose
`cgraphclones.cc` implements the mechanics behind function cloning in GCC’s callgraph: duplicating edges, generating new declarations and names, preserving or redirecting profile data, duplicating thunks when necessary, building virtual clones for IPA transforms, and materializing those virtual clones into real function bodies later.

## Important APIs/Data Structures
- `cgraph_edge::clone` duplicates a call edge into another caller node, preserving direct/indirect/callback/speculative metadata and optionally subtracting profile from the original edge.
- `set_new_clone_decl_and_node_flags` normalizes visibility/linkage flags on newly created private clones.
- `duplicate_thunk_for_node` and `cgraph_edge::redirect_callee_duplicating_thunks` preserve thunk semantics when callers are redirected to a clone.
- `cgraph_node::expand_all_artificial_thunks` recursively expands thunk callers that were synthesized during redirection.
- `dump_callgraph_transformation` emits clone events into the IPA clone dump stream and records the affected nodes in `symtab->cloned_nodes`.
- `localize_profile` and `cgraph_node::create_clone` handle profile-count propagation when a new clone takes part of an original node’s execution.
- `clone_function_name_numbered`, `clone_function_name`, `clone_identifier`, and `is_valid_asm_symbol` generate assembler-safe names for new clone declarations.
- `cgraph_node::create_virtual_clone` creates metadata-only clones with optional `ipa_replace_map` and `ipa_param_adjustments`, without copying the body immediately.
- `cgraph_node::find_replacement`, `set_call_stmt_including_clones`, `create_edge_including_clones`, and `remove_symbol_and_inline_clones` maintain clone-tree consistency during later edits and removals.
- `create_version_clone`, `create_version_clone_with_body`, `update_call_expr`, `remove_from_clone_tree`, and `materialize_clone` cover full versioned-body creation and deferred body materialization.

## Control Flow
- Edge duplication starts in `cgraph_edge::clone`, which chooses between direct and indirect edge creation, copies indirect-call metadata variants, mirrors flags, updates original profile if requested, and notifies edge-duplication hooks.
- `cgraph_node::create_clone` builds a new `cgraph_node`, copies function metadata and clone annotations, redirects selected callers to the clone, duplicates all existing direct and indirect outgoing edges, clones references, inserts the new node into the clone tree, adjusts profile state, and triggers duplication hooks.
- `create_virtual_clone` uses `copy_node` or parameter-adjusted declarations to make a new decl, clears body pointers, assigns a new name, delegates most structural work to `create_clone`, then records replacement-map references and pending IPA transforms.
- When a redirection targets a thunked callee, `redirect_callee_duplicating_thunks` routes through `duplicate_thunk_for_node`, which recursively recreates thunk chains and formal-parameter layouts as needed before redirecting the original edge.
- `create_version_clone_with_body` is the eager versioning path: it creates a fresh decl, optionally validates target attributes, clones callgraph structure with `create_version_clone`, copies the GIMPLE body through `tree_function_versioning`, localizes the new symbol, updates all redirected call statements, and fires insertion hooks.
- Deferred clones remain in the clone tree until `materialize_clone` is called. That routine ensures the source body is loaded, clears statement pointers in existing refs, invokes `tree_function_versioning` to build the real body, dumps before/after functions if enabled, then detaches the node from the clone tree and possibly releases the original body.

## Dependencies
- The file depends on GCC back-end and middle-end subsystems including trees, GIMPLE, EH/CFG helpers, inlining, attributes, dump infrastructure, symbol summaries, VRP/profile utilities, IPA constant propagation metadata, thunk metadata, and clone metadata.
- It relies on the declarations and invariants from [sources/gcc/gcc/cgraph.h](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cgraph.h), plus summary helpers from `symtab-thunks.h` and `symtab-clones.h`.
- Body copying and signature rewriting are delegated to helpers such as `tree_function_versioning` and `ipa_param_body_adjustments`.

## Integration Points
- Clone creation and materialization are consumed by IPA passes that need versioned or specialized functions, especially constant propagation, inlining, splitting, multiversioning, and LTO materialization.
- Hook calls on `symtab` (`call_edge_duplication_hooks`, `call_cgraph_duplication_hooks`, `call_cgraph_insertion_hooks`) are the synchronization mechanism for analyses that cache per-node or per-edge summaries.
- Name-generation utilities are externally visible via declarations in `cgraph.h` and are reused by other code that needs clone-compatible symbol names.
- `materialize_clone` and `create_version_clone_with_body` bridge callgraph metadata with actual GIMPLE body generation, tying this file into both IPA planning and later execution stages.

## Risks
- Clone correctness depends on maintaining multiple coupled structures at once: caller redirection, edge duplication, reference cloning, clone-tree links, thunk chains, and profile counts.
- Profile updates are nuanced, especially with `update_original`, nested inlining, and partial training mode; mistakes can silently skew cost models.
- Versioned clone creation can fail late when target attributes are invalid, which means callers must handle partially prepared declarations carefully.
- `set_call_stmt_including_clones` and `create_edge_including_clones` walk clone trees sharing bodies; stale trees or missing edges can propagate incorrect call statements across descendants.
- `materialize_clone` clears statement pointers in references before rebuilding the body, so any consumer assuming stable statement identity across materialization would be broken.

## Test/Build Signals
- The file contains many internal assertions (`gcc_checking_assert`, `gcc_assert`, `gcc_unreachable`) that validate clone/thunk invariants in checking builds.
- `dump_callgraph_transformation` and `symtab->dump_file` instrumentation provide traceability for clone activity when GCC is built or run with clone-dump support.
- There is no local standalone test harness here; validation is primarily integration-based through IPA passes, clone dump inspection, and downstream cgraph verification routines.
