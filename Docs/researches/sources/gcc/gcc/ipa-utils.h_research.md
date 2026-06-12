# Research: sources/gcc/gcc/ipa-utils.h

## Purpose
This header is the shared declaration surface for GCC interprocedural-analysis utilities. It groups together callgraph traversal helpers, profile-merging utilities, control-flow queries, and cross-file declarations for several IPA subsystems so that passes can share common graph and summary operations without depending on each implementation file directly.

## Important APIs/Data Structures
`struct ipa_dfs_info` is the file's central local data structure. It stores Tarjan/SCC traversal state in `dfn_number`, `low_link`, and `scc_no`, plus bookkeeping flags such as `new_node` and `on_stack`. `next_cycle` links nodes within a reduced SCC representation, and `aux` provides extension storage to callers.

The main traversal APIs are:

- `ipa_print_order`
- `ipa_reduced_postorder`
- `ipa_free_postorder_info`
- `ipa_get_nodes_in_cycle`
- `ipa_edge_within_scc`
- `ipa_reverse_postorder`

The main semantic and profile APIs are:

- `get_base_var`
- `ipa_merge_profiles`
- `recursive_call_p`
- `stmt_may_terminate_function_p`
- `find_always_executed_bbs`

The header also exposes cross-module hooks from other IPA components, especially:

- purity/const propagation
- profile propagation
- ICF and SRA finalization
- devirtualization and ODR/type-inheritance utilities

The inline overloads around `possible_polymorphic_call_targets` and `possible_polymorphic_call_target_p` are important because they normalize edge-based and `OBJ_TYPE_REF`-based call queries into the same underlying devirtualization API.

## Control Flow
This header mixes plain declarations with a few inline adapters. The inline control flow is mostly normalization:

- edge-based polymorphic calls build an `ipa_polymorphic_call_context`, extract `cgraph_polymorphic_indirect_info`, assert usability, and forward to the main target-discovery routine
- tree/call based queries construct a context from `current_function_decl` and the `OBJ_TYPE_REF`
- dump and predicate helpers short-circuit if the indirect-call metadata is not usable

The non-inline declarations imply several broader workflows:

- SCC and postorder discovery for callgraph passes
- profile merging when semantically equivalent functions or clones are folded
- CFG/path reasoning for modref and other summary passes
- devirtualization and ODR reasoning during LTO and class-hierarchy analysis

## Dependencies
The header depends heavily on GCC middle-end types and globals:

- `cgraph_node`, `cgraph_edge`, `varpool_node`, and `symtab` infrastructure
- `tree`, `gimple`, and `function`
- IPA polymorphic-call context and indirect-call metadata
- LTO state such as `in_lto_p`, `flag_lto`, `flag_wpa`, and incremental-link flags

Its devirtualization declarations create direct coupling to `ipa-devirt.cc`, while the summary and finalization hooks link it to `ipa-pure-const.cc`, `ipa-profile.cc`, `ipa-icf.cc`, and `ipa-sra.cc`.

## Integration Points
`ipa.cc` uses the traversal and variable-analysis declarations from this header, and visibility/reachability code relies on the type-linkage and polymorphic-target helpers declared here.

The inline ODR/type helpers are integration points for LTO type merging, virtual-call speculation, warning emission, and TBAA canonicalization.

The CFG-oriented utilities integrate with summary builders such as modref, which need to reason about blocks that always execute or statements that may terminate a function early.

## Risks
The header is a wide aggregation point rather than a narrow interface. That makes it convenient, but it also increases coupling between IPA passes and makes `node->aux`-based protocols fragile if multiple traversals overlap without cleanup.

Several APIs encode nuanced semantics in booleans or small integers. Examples include `ipa_reduced_postorder`'s `reduce` and `ignore_edge` parameters, `strub`-style compatibility levels in related code, and the "complete" / "speculative" split in polymorphic target enumeration. Callers need to know exactly which guarantee each result provides.

The ODR and LTO helpers also depend on compilation phase. Functions such as `type_with_linkage_p`, `odr_type_p`, and `lto_streaming_expected_p` are only valid under specific states, so misuse outside those states can silently misclassify types.

## Test/Build Signals
This header exposes many APIs that are validated indirectly by IPA pass execution rather than standalone tests. Build signals include:

- inline `gcc_checking_assert` guards in polymorphic-call helpers and type predicates
- phase-sensitive comments that document required preconditions
- widespread use by multiple IPA passes, so interface breakage will usually surface quickly at compile time

The strongest runtime validation comes from dump output and checking builds in the implementation files rather than from this header alone.
