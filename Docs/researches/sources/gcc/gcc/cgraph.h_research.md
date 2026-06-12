# Research: sources/gcc/gcc/cgraph.h

## Purpose
`cgraph.h` is the central interface for GCC's interprocedural symbol table and callgraph. It defines the object model used to represent top-level entities, functions, variables, aliases, indirect-call metadata, clone relationships, and the global `symbol_table` coordinator that later passes mutate.

## Important APIs/Data Structures
- `toplevel_node`, `symtab_node`, `cgraph_node`, `varpool_node`, and `asm_node` define the inheritance tree for top-level IR entities.
- `availability` and `symbol_partitioning_class` capture whole-program visibility and partitioning semantics that IPA and LTO decisions rely on.
- `symtab_node` exposes generic symbol operations such as `register_symbol`, `remove`, `reset`, `create_reference`, `clone_references`, `get_availability`, alias walking, section/comdat helpers, and removal predicates.
- `cgraph_node` adds function-specific state and APIs:
  `create_edge`, `create_indirect_edge`, `record_stmt_references`, `analyze`, `create_clone`, `create_virtual_clone`, `create_version_clone`, `create_version_clone_with_body`, `materialize_clone`, `expand`, `mark_address_taken`, and clone-tree traversal helpers.
- `cgraph_edge` models call edges, including direct, indirect, speculative, and callback edges. Key APIs are `set_call_stmt`, `redirect_callee`, `redirect_callee_duplicating_thunks`, `make_direct`, `make_speculative`, `make_callback`, `clone`, `resolve_speculation`, `redirect_call_stmt_to_callee`, `rebuild_edges`, and `rebuild_references`.
- `ipa_replace_map`, `cgraph_simd_clone`, `cgraph_function_version_info`, `cgraph_indirect_call_info`, `cgraph_simple_indirect_info`, and `cgraph_polymorphic_indirect_info` carry transformation metadata consumed by cloning, devirtualization, and multiversioning code.
- `symbol_table` owns global lists, hashes, IDs, hook registries, and lifecycle transitions through `symtab_state`. Its APIs cover registration, iteration, reachability cleanup, output, hook notification, asm-name lookup, and summary-id management.

## Control Flow
- Frontends and middle-end producers create or fetch nodes through `symtab_node::get_create`, `cgraph_node::get_create`, and `varpool_node::get_create`, then register them into the global `symtab`.
- GIMPLE and IPA passes create `cgraph_edge` objects as calls are discovered or transformed, with references tracked separately through `ipa_ref` lists anchored on `symtab_node`.
- Clone-producing optimizations use the clone APIs on `cgraph_node`, then rely on clone trees (`clone_of`, `clones`, sibling links) plus duplication hooks to propagate analysis state.
- Late materialization paths transition virtual clones into concrete bodies via `materialize_clone`, while expansion/output phases iterate the symbol table and function/variable subsets through `symbol_table` iterators.
- Verification and debug entry points are embedded throughout the API surface, reflecting that consistency is expected to be checked after structural mutations.

## Dependencies
- Direct includes show that the header depends on GCC profiling (`profile-count.h`), reference tracking (`ipa-ref.h`), plugin exposure (`plugin-api.h`), and parameter-adjustment metadata (`ipa-param-manipulation.h`).
- Many declarations use GCC core IR types such as `tree`, `gimple`, `basic_block`, `function`, `machine_mode`, and GC-managed containers (`vec`, `hash_table`, `hash_map`, `hash_set`, GTY annotations).
- Clone and thunk summaries are abstracted through `function_summary` specializations declared here and implemented elsewhere.

## Integration Points
- [sources/gcc/gcc/cgraphbuild.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cgraphbuild.cc) uses `cgraph_node::record_stmt_references`, `create_edge`, `create_indirect_edge`, `record_references_in_initializer`, and the rebuild APIs declared here.
- [sources/gcc/gcc/cgraphclones.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/cgraphclones.cc) implements the clone and edge-duplication methods declared in this header, including clone-tree maintenance and name generation.
- Hook lists in `symbol_table` are the extension seam for IPA summaries and other analyses that must react to node/edge insertion, duplication, and removal.
- The `symtab_state` enum and `get_body`/`materialize_clone` contracts tie the header into LTO streaming, WPA/LTRANS, and expansion phases.

## Risks
- This API is highly stateful: many predicates and transformations depend on subtle flag combinations such as `definition`, `local`, `externally_visible`, `address_taken`, `thunk`, `speculative`, and `inlined_to`. Incorrect updates can invalidate later IPA assumptions.
- Clone handling is structurally delicate because clone trees, redirected callers, duplicated thunks, and copied references must stay in sync.
- The separation between call edges and non-call references is easy to misuse; stale `ipa_ref` state can survive if a pass updates calls but not references.
- Indirect/speculative/callback edge variants embed nontrivial invariants around shared call statements and statement UIDs, which makes ad hoc mutation risky.

## Test/Build Signals
- The header exposes many `DEBUG_FUNCTION verify...` entry points (`verify`, `verify_node`, `verify_cgraph_nodes`, `verify_symtab_nodes`) that serve as built-in structural validation hooks in checking builds.
- `checking_verify_*` wrappers gate deeper verification on `flag_checking`, indicating GCC expects these invariants to be exercised primarily in assert-enabled builds.
- The presence of dump APIs (`dump`, `dump_graphviz`, `debug`, `dump_cgraph`, `dump_varpool`) provides inspection signals rather than standalone tests; this file itself does not define a direct test harness or build target.
