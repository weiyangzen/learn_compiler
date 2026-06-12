# Research: sources/gcc/gcc/symtab.cc

## Purpose
`symtab.cc` implements major pieces of GCC's symbol-table runtime for functions, variables, aliases, sections, references, comdat groups, visibility, and symbol equivalence queries. It is one of the central glue files connecting front-end declarations, callgraph/varpool nodes, linker-visibility semantics, and middle-end optimization queries.

## Important APIs/data structures
- Assembler-name management: `decl_assembler_name_hash`, `assembler_names_equal_p`, `decl_assembler_name_equal`, `insert_to_assembler_name_hash`, `unlink_from_assembler_name_hash`, `symtab_prevail_in_asm_name_hash`, `change_decl_assembler_name`.
- Symbol lifecycle: `symtab_node::register_symbol`, `unregister`, `remove`.
- Reference graph APIs: `create_reference`, `maybe_create_reference`, `clone_references`, `clone_referring`, `clone_reference`, `find_reference`, `remove_stmt_references`, `remove_all_references`, `remove_all_referring`.
- Comdat/section/priority management: `remove_from_same_comdat_group`, `add_to_same_comdat_group`, `dissolve_same_comdat_group_list`, `set_section*`, `priority_info`, `set_init_priority`, `set_fini_priority`.
- Verification/debugging: `dump*`, `verify_base`, `verify`, `verify_symtab_nodes`, `check_ifunc_callee_symtab_nodes`.
- Alias and semantic queries: `make_decl_local`, `copy_visibility_from`, `ultimate_alias_target_1`, `fixup_same_cpp_alias_visibility`, `resolve_alias`, `noninterposable_alias`, `semantically_equivalent_p`, `equal_address_to`, `binds_to_current_def_p`.
- Partitioning/alignment/output decisions: `get_partitioning_class`, `address_matters_p`, `can_increase_alignment_p`, `increase_alignment`, `definition_alignment`, `output_to_lto_symbol_table_p`.
- Supporting data includes `ipa_ref_use_name`, `ld_plugin_symbol_resolution_names`, the assembler-name sharing list on each node, section hash entries, init-priority maps, and the temporary `ifunc_ref_map`.

## Control flow
- Symbol registration starts with `symtab_node::register_symbol`, which delegates to the owning `symbol_table`, stores the backpointer in the decl, clears reference lists, and finally inserts the node into the assembler-name hash.
- Unregistration reverses that process carefully: references and referring edges are dropped, section/comdat state is cleaned, symbol-table ownership is released, decl backpointers are repaired, assembler-name hash links are removed, and priority hash entries are cleared.
- Reference creation is bidirectional. `create_reference` appends to the source node's `references` vector and to the target node's `referring` vector, with special ordering for alias references and repair logic when vector reallocation moves elements.
- Alias resolution is a staged process:
- `resolve_alias` first detects cycles by walking already analyzed alias chains.
- It marks the node as an analyzed definition alias, creates an `IPA_REF_ALIAS` reference to the final target, synchronizes comdat and section state, optionally fixes C++ implicit alias visibility, propagates address-taken state, and retargets child aliases where appropriate.
- Queries such as `ultimate_alias_target_1`, `noninterposable_alias`, `semantically_equivalent_p`, and `equal_address_to` then reason over that alias/reference graph while mixing availability and linker-interposition semantics.
- Verification code traverses many invariants: node kinds, backpointers, assembler-name hash shape, alias/weakref transparency rules, comdat circular lists, section consistency, and IFUNC propagation.
- Partitioning/output decisions (`get_partitioning_class`, `output_to_lto_symbol_table_p`) mix declaration properties, clone state, comdat/one-only semantics, visibility, and actual usage/referral information.
- Alignment and nonzero-address queries are optimization-facing flows. They answer whether the compiler may strengthen assumptions about symbol layout or symbol identity without violating linker semantics.

## Dependencies
- Deeply tied to GCC middle-end and LTO infrastructure: `cgraph.h`, `lto-streamer.h`, `varasm.h`, `langhooks.h`, `ipa-utils.h`, `calls.h`, `attribs.h`, `builtins.h`, and `fold-const.h`.
- Uses many GCC container and utility types: `hash_map`, `bitmap`, `profile` helpers, RTL objects, and `tree` declaration/query macros.
- Interacts with linker/plugin resolution enums and target-specific visibility behavior.

## Integration points
- Every callgraph or varpool node creation/removal path depends on this file's registration and cleanup semantics.
- Alias handling integrates front-end declarations, linker semantics, and optimization queries used by inliner, devirtualization, constant folding, and LTO partitioning.
- Reference graph APIs are consumed by passes that record loads, addresses, writes, and alias relations between symbols.
- IFUNC handling and `output_to_lto_symbol_table_p` connect the middle end to linker-visible symbol export/import decisions.

## Risks
- This file encodes many linker/ABI assumptions. Small local edits can break alias equivalence, comdat grouping, or visibility reasoning in subtle cross-TU cases.
- Reference vectors hold internal back-indexes into other nodes' `referring` vectors; any missed repair after mutation can corrupt the graph.
- Alias resolution mixes mutable symbol-table updates with validation and propagation to existing aliases, which is hard to reason about under cloning/LTO merge scenarios.
- Optimization helpers like `equal_address_to`, `nonzero_address`, and `binds_to_current_def_p` deliberately make aggressive assumptions; regressions here can miscompile rather than just lose optimization.
- Verification is broad but optional; release builds may not catch corrupt intermediate state early.

## Test/build signals
- The file contains extensive `gcc_checking_assert`, `gcc_assert`, and `verify*` logic, so checking-enabled builds are an important signal.
- Good regression coverage should include alias cycles, weakrefs, transparent aliases, same-body C++ aliases, comdat locals, IFUNC resolvers, LTO partitioning, and address-comparison optimizations.
- Dump helpers and Graphviz output provide debugging signals when symbol/reference topology is wrong, but most correctness is integration-tested across front ends and IPA/LTO passes.
