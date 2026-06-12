# Research: sources/gcc/gcc/cgraph.cc

## Purpose

`sources/gcc/gcc/cgraph.cc` is the implementation core for GCC's call graph layer. It manages the function-level graph used by interprocedural analysis and optimization: functions are represented as `cgraph_node` instances, call sites as `cgraph_edge` instances, and function/alias/thunk relationships are folded into the same symbol-table-backed model. Beyond storing graph structure, the file also owns lifecycle operations such as node creation, edge creation/removal, alias/thunk construction, clone/version bookkeeping, profile propagation, call-site rewriting, body release/materialization, and internal consistency verification.

At a practical level, this file is where GCC keeps the call graph synchronized with mutable GIMPLE bodies. If a pass changes a `GIMPLE_CALL`, creates speculative targets, redirects a callee, removes a function body, or materializes an LTO body, the update path usually runs through logic here.

## Important APIs and Data Structures

### Global state

- `symbol_table *symtab`: global symbol-table context used throughout the file.
- `symtab_node *x_cgraph_nodes_queue`: lowering queue head, exposed as `cgraph_nodes_queue`.
- `cgraph_fnver_htab`: GC-managed hash table mapping a `cgraph_node` UID to `cgraph_function_version_info`.
- `version_info_node`: GC root used while allocating function-version records.

### Hook lists

The file defines four hook-list node types used by `symbol_table`:

- `cgraph_edge_hook_list`: edge removal hooks.
- `cgraph_node_hook_list`: node insertion/removal hooks.
- `cgraph_2edge_hook_list`: edge duplication hooks.
- `cgraph_2node_hook_list`: node duplication hooks.

These make cgraph mutations observable to other IPA subsystems without hard-coding every dependency into this file.

### Node and edge primitives

- `cgraph_node::create`, `get_create`, `create_alias`, `create_same_body_alias`, `create_thunk`: create function graph nodes and specialized symbol variants.
- `symbol_table::create_edge`, `cgraph_node::create_edge`, `create_indirect_edge`: allocate and link direct/indirect call edges.
- `cgraph_edge::remove`, `cgraph_node::remove_callees`, `remove_callers`, `remove`, `release_body`: tear down graph state and associated body state safely.

### Call-site indexing

- `cgraph_edge_hasher`
- `cgraph_add_edge_to_call_site_hash`
- `cgraph_update_edge_in_call_site_hash`
- `cgraph_node::get_edge`
- `cgraph_edge::set_call_stmt`

The caller-local `call_site_hash` is the main fast path from a `gcall *` to its cgraph edge. The implementation has special handling for speculative edges and callback edges so the hash always points at the structurally authoritative edge for a statement.

### Speculative and callback call modeling

- `cgraph_edge::make_speculative`, `resolve_speculation`, `make_direct`
- `first_speculative_call_target`, `speculative_call_for_target`, `num_speculative_call_targets_p`
- `make_callback`, `get_callback_carrying_edge`, `first_callback_edge`, `next_callback_edge`, `purge_callback_edges`

Speculative calls are modeled as one indirect edge plus one or more synthetic direct edges and matching `IPA_REF_ADDR` references. Callback modeling uses synthetic edges attached to a carrying call edge so IPA can reason about functions passed indirectly through callback-style APIs.

### Attribute and availability propagation

- `get_availability`
- `can_be_local_p`, `make_local`
- `set_nothrow_flag`, `set_malloc_flag`, `add_detected_attribute`
- `set_noreturn_flag`, `set_const_flag`, `set_pure_flag`
- `cannot_return_p`, `can_remove_if_no_direct_calls_p`, `will_be_removed_from_program_if_no_direct_calls_p`, `only_called_directly_p`

These APIs propagate semantic properties across aliases, thunks, and SIMD clones while respecting interposition and COMDAT visibility rules.

### Body access and transformation

- `get_untransformed_body`
- `get_body`
- `get_fun`
- `release_function_body`
- `cgraph_update_edges_for_call_stmt`
- `cgraph_edge::redirect_call_stmt_to_callee`

This is the bridge between persistent call graph metadata and mutable function IR.

### Verification and diagnostics

- `cgraph_edge::verify_count`
- `cgraph_edge::verify_corresponds_to_fndecl`
- `verify_speculative_call`
- `cgraph_node::verify_node`
- `cgraph_node::verify_cgraph_nodes`
- `dump`, `dump_graphviz`, `dump_cgraph`, `debug`
- `cgraph_inline_failed_string`, `cgraph_inline_failed_type`

The verification logic is extensive and encodes the file's main invariants.

## Control Flow

### 1. Construction and registration

`cgraph_node::create` allocates a fresh node from `symtab->create_empty`, initializes symbol properties from the declaration and its attributes, registers the symbol, and records nested-function relationships. `get_create` either returns an existing non-inline-clone node or creates a new root and repairs clone-tree ownership if only inline clones existed so far.

Alias and thunk creation extend this path:

- `create_alias` marks a node as a defining alias and tracks weakref/ifunc properties.
- `create_same_body_alias` is gated by assembler support and parser/global-info state.
- `create_thunk` either reuses or creates a node, marks it as a definition, and stores thunk adjustment metadata.

### 2. Edge creation and indexing

`symbol_table::create_edge` allocates the edge, assigns a stable UID, stores counts and call-site information, and optionally computes derived properties such as throw behavior, polymorphic-constructor/destructor state, and COMDAT-local reachability hints. `cgraph_node::create_edge` and `create_indirect_edge` then splice the edge into the caller/callee lists and initialize indirect-call metadata if needed.

When a real `gcall *` exists, the edge may also be inserted into `caller->call_site_hash`. The hash deliberately prefers:

- the direct member of a speculative sequence, not the indirect one;
- the callback-carrying edge, not synthetic callback-only edges.

### 3. Call-site mutation

The central mutation path is `cgraph_edge::set_call_stmt`, which updates a single edge's statement pointer while preserving hash-table invariants and recursively updating derived speculative/callback edges when requested.

For more semantic rewrites, `cgraph_edge::redirect_call_stmt_to_callee` updates the underlying GIMPLE call so it matches the edge's callee. That path handles:

- speculative call expansion into conditionalized direct calls;
- callback argument replacement;
- clone parameter adjustments through `ipa_param_adjustments`;
- noreturn call cleanup;
- static-chain removal;
- unused-argument cleanup;
- synchronized propagation to cloned bodies via `set_call_stmt_including_clones`.

If a pass edits a `GIMPLE_CALL` directly, `cgraph_update_edges_for_call_stmt` reconciles the graph afterward. It can preserve an existing edge, redirect a speculative edge into a direct edge, or delete and recreate the edge if the effective callee changed.

### 4. Speculative and callback flows

Speculation starts from an indirect edge. `make_speculative` marks the indirect edge speculative, creates a synthetic direct edge to the predicted target, adds a matching `IPA_REF_ADDR` reference, and decrements the residual count on the indirect edge. `resolve_speculation` later collapses or removes individual speculative targets while keeping counts, references, and call-site hash entries consistent. `make_direct` is the convergence path that turns an indirect/speculative edge back into an ordinary direct call edge.

Callbacks are parallel but distinct. `make_callback` creates synthetic call edges used only as optimization evidence. Pairing is recovered by `(call_stmt, lto_stmt_uid)` plus `has_callback`/`callback` flags. Cleanup is explicit through `purge_callback_edges`.

### 5. Removal and body release

Graph teardown is careful and layered:

- `remove_callees` frees outgoing edges and clears the call-site hash.
- `remove_callers` frees incoming edges and also deletes attached callback edges when needed.
- `release_body` destroys GIMPLE/SSA/CFG state, frees LTO decl-state attachments, removes callees and references, and defends against releasing bodies before clone materialization.
- `remove` unregisters the node from hooks, disconnects callers/callees, tears down clone/version relationships, opportunistically releases bodies, and finally releases the symbol-table entry.

This file treats clone trees as first-class ownership structures. Removal can reparent sibling clones or deliberately leave clones detached when unreachable functions are being removed in non-bottom-up order.

### 6. LTO body materialization and IPA transforms

`get_untransformed_body` loads a function body from LTO sections on demand, materializing parent clones first if required. `get_body` builds on that by applying pending IPA transforms, updating SSA, rebuilding edges, and dropping dominance info afterward. This makes the call graph the synchronization point between delayed body loading and post-load IPA rewrites.

### 7. Verification

`verify_node` is effectively the file's executable specification. It checks:

- count compatibility between nodes, edges, BB counts, and inline ownership;
- speculative-sequence adjacency, IDs, ref pairing, and target counts;
- alias/thunk structural rules;
- callback edge pairing and attribute consistency;
- clone-tree double-link integrity;
- correspondence between `GIMPLE_CALL`s and cgraph edges;
- nested-function list consistency;
- COMDAT-local and semantic-interposition invariants.

Failure ends in `internal_error`, so this path is both a debugging aid and a contract enforcer for IPA passes.

## Dependencies

The file depends heavily on GCC middle-end and IPA infrastructure included at the top of the file:

- IR and CFG: `tree.h`, `gimple.h`, `gimple-iterator.h`, `tree-cfg.h`, `tree-ssa.h`, `tree-dfa.h`, `cfgloop.h`
- symbol/call graph interfaces: `cgraph.h`, `symtab-thunks.h`, `symtab-clones.h`, `symbol-summary.h`
- IPA and inlining support: `ipa-utils.h`, `ipa-cp.h`, `ipa-prop.h`, `ipa-fnsummary.h`, `ipa-inline.h`
- profiling: `profile.h`, `predict.h`, `value-prof.h`, `sreal.h`
- LTO: `lto-streamer.h`
- diagnostics and dumps: `print-tree.h`, `gimple-pretty-print.h`, `selftest.h`
- EH and transforms: `tree-eh.h`, `tree-into-ssa.h`, `gimplify.h`

The control logic also relies on target- and language-facing hooks such as `targetm.compare_version_priority`, alias support capability checks, and callback attribute helpers.

## Integration Points

### Symbol table

This file is tightly integrated with the global symbol table. Node creation ultimately calls symbol registration methods inherited from `symtab_node`, and teardown ends with `symtab->release_symbol`. Many decisions here, especially availability, alias traversal, and COMDAT handling, are really symbol-table policy implemented at the cgraph layer.

### GIMPLE and optimization passes

Passes that mutate calls or clone functions integrate through:

- `cgraph_update_edges_for_call_stmt`
- `cgraph_edge::redirect_call_stmt_to_callee`
- `get_body` / `get_untransformed_body`
- hook registration APIs on `symbol_table`

This lets IPA passes keep call graph metadata aligned with transformed IR without each pass reimplementing graph maintenance.

### LTO

The LTO path is explicit. Bodies may not exist yet, edges can carry `lto_stmt_uid` instead of `call_stmt`, and `get_untransformed_body` loads bodies lazily from named LTO sections. `possibly_call_in_translation_unit_p` also provides an LTO-specific approximation for TU-local reachability before full symbol merging.

### Alias/thunk/clone machinery

The file is one of the main integration points for symbol aliases, thunks, inline clones, former clones, SIMD clones, and semantically identical function versions. That is why so many APIs recurse through aliases or callers that are thunks rather than stopping at the current node.

### Diagnostics and selftests

Debug dumping, Graphviz dumping, inline-failure reason formatting, and the `selftest::symbol_table_test` harness are all anchored here. This file is not only a data-structure implementation; it also exposes the main observability hooks for debugging call-graph corruption.

## Risks

### High invariant density

The implementation maintains multiple overlapping representations of the same call relation:

- caller/callee linked lists,
- caller-local call-site hash,
- speculative direct-edge sequences,
- callback edge groupings,
- `IPA_REF_ADDR` references,
- clone and alias trees.

Any pass that updates only one of these views risks latent corruption that may not surface until verification or a later IPA phase.

### Speculative/callback complexity

Speculative edges and callback edges are the sharpest parts of the file. Both reuse a single `call_stmt` to describe multiple synthetic edges, and both rely on extra flags plus `lto_stmt_uid` pairing. The code is careful, but maintenance risk is high because a seemingly local change to hash selection, edge removal, or statement rewriting can break structural assumptions elsewhere.

### Body lifetime hazards

`release_body`, `remove`, and `get_body` are intertwined with clone state and LTO materialization. Releasing too early can invalidate clone materialization or strand statement pointers. The file already contains checking assertions for this, which is a good signal that the failure mode is real.

### Availability/interposition subtleties

Many property-propagation routines intentionally weaken conclusions when a symbol can be interposed. That is correct, but easy to regress: a pass that assumes alias/thunk propagation is unconditional can silently over-optimize externally visible code.

### Notable local anomaly

In this revision, `cgraph_node::scale_profile_to` computes `num` and `den` via `combine_with_ipa_count` and `adjust_for_ipa_scaling`, but the function body shown here stops without an `apply_scale (num, den)` call. If that is intentional, the scaling is completed elsewhere through side effects on the temporary values; if not, this is a drift point worth checking because the helper otherwise looks like a wrapper that should eventually rescale edge and node counts.

## Test/Build Signals

The strongest built-in signal is structural verification:

- `cgraph_node::verify_node` performs deep consistency checking and terminates with `internal_error` on failure.
- `cgraph_node::verify_cgraph_nodes` walks all functions and runs node verification.
- `verify_speculative_call` adds targeted coverage for speculative-call modeling.

The file also contains explicit selftest coverage under `CHECKING_P`:

- `selftest::symbol_table_test` swaps in a temporary `symbol_table`, creates nodes twice, and checks that ordering is deterministic.
- `cgraph_cc_tests` runs that selftest.

Build/debug signals also exist through dump streams initialized by `symbol_table::initialize`, including the cgraph dump and clones dump. Many mutation paths emit detailed logging when dumping is enabled, which is useful for validating pass behavior even when no dedicated unit test exists.
