# Research: sources/gcc/gcc/ipa-locality-cloning.cc

## Purpose

`ipa-locality-cloning.cc` implements GCC's locality-aware IPA cloning pass used during WPA/LTO partition planning. It groups hot call chains into partitions to improve code locality, creates out-of-line local clones when a frequently used callee is already committed to another partition, redirects eligible callers to those clones, and preserves enough profile and inline-clone structure for later LTO partitioning stages to place code accordingly.

## Important APIs and Data Structures

- Global partition and clone maps:
  - `vec<locality_partition> locality_partitions`
  - `node_to_clone`
  - `clone_to_node`
  - `node_to_ch_info`
  - `templ_hash_map`
- Partition/order metadata:
  - `struct locality_partition_def` from `ipa-locality-cloning.h`
  - `struct locality_order`
  - `struct templ_info`
  - `struct locality_callee_info`
  - `struct locality_info`
  - `struct profile_stats`
- Locality-information builders:
  - `create_locality_info`
  - `populate_caller_locality_info`
  - `populate_callee_locality_info`
  - `populate_templ_info`
  - `sort_all_callees_default`
  - `callee_templ_cmp`
  - `order_templ_hashes`
- Partition and clone helpers:
  - `create_partition`
  - `add_node_to_partition`
  - `node_partitioned_p`
  - `node_in_partition_p`
  - `partition_callchain`
  - `create_locality_clone`
  - `clone_node_as_needed`
  - `adjust_recursive_callees`
  - `inline_clones`
  - `adjust_profile_info`
  - `adjust_profile_info_for_non_self_rec_edges`
- Driver and pass entry points:
  - `locality_determine_ipa_order`
  - `locality_determine_static_order`
  - `locality_partition_and_clone`
  - `lc_execute`
  - `pass_ipa_locality_cloning`
  - `make_pass_ipa_locality_cloning`

## Control Flow

- Pass gate and top-level execution:
  - `pass_ipa_locality_cloning::gate` only enables the pass under `flag_wpa && flag_ipa_reorder_for_locality`.
  - `execute` calls `lc_execute`, which clears `node->aux`, allocates all working hash maps, and delegates to `locality_partition_and_clone`.
- Building locality metadata:
  - `create_locality_info` allocates one `locality_info` per node and fills caller/callee frequency summaries.
  - `populate_callee_locality_info` recursively walks direct callees and inlined callees, coalescing frequencies per ultimate callee so partitioning operates on unique logical callees rather than raw edges.
  - When template heuristics are enabled, `populate_templ_info` demangles function names, detects template components, hashes the template suffix, and records frequency counts in `templ_hash_map`.
- Determining call-chain order:
  - `locality_determine_ipa_order` uses IPA profile counts when present, prioritizing entry nodes by execution count and fallback edge-frequency order.
  - `locality_determine_static_order` falls back to static edge-frequency heuristics, optionally refined by template-type grouping through `order_templ_hashes` and `static_profile_templ_cmp`.
  - If any candidate node is marked `no_reorder`, the pass abandons locality planning and falls back to the default balanced model.
- Partition construction:
  - `locality_partition_and_clone` creates the first partition, iterates ordered entry nodes, starts new partitions when the current one exceeds the size budget, adds the entry node, and recursively processes its call chain with `partition_callchain`.
  - `add_node_to_partition` records the partition id in `node->aux`, accumulates instruction size from `ipa_size_summaries`, and recursively pulls in inline clones, duplicate symbols, thunks, and aliases so partition membership reflects actual codegen dependencies.
- Clone-or-redirect decisions:
  - `partition_callchain` examines each unique callee of the current node.
  - If the callee is unpartitioned, it is placed in the current partition and recursion continues.
  - If the callee is already partitioned elsewhere, the pass checks whether an existing locality clone is already present in the current partition; if so it redirects callers to that clone.
  - Otherwise, when the cloning model, size cutoff, and frequency cutoff allow it, `clone_node_as_needed` creates a new locality clone.
- Clone creation and repair:
  - `create_locality_clone` creates a new decl/name, redirects all eligible callers in the current partition, and copies pending IPA transforms.
  - `adjust_recursive_callees` retargets recursive or alias-mediated recursive edges from the cloned body back to the clone or the appropriate cloned `inlined_to` owner.
  - `inline_clones` recreates the chain of inlined callees below a newly cloned out-of-line function, preserving the exclusive inlined subgraph expected by the call graph.
  - `adjust_profile_info` and `adjust_profile_info_for_non_self_rec_edges` rescale node counts and callee-edge counts after redirection so profile-driven later passes still see coherent execution weights.

## Dependencies

- Core GCC call graph and IPA infrastructure:
  - `cgraph.h`
  - `symbol-summary.h`
  - `symtab-clones.h`
  - `symtab-thunks.h`
  - `tree-pass.h`
- Profitability and sizing support:
  - `ipa-fnsummary.h`
  - `ipa-prop.h`
  - `ipa-cp.h`
  - `sreal.h`
- Locality-specific interfaces:
  - `ipa-locality-cloning.h`
  - LTO locality flags/params read through GCC option infrastructure
- Template-name heuristics depend on:
  - `demangle.h`
  - demangler component inspection
- The pass also includes `ipa-modref-tree.h` and `ipa-modref.h`, but those headers are not central to the main partitioning algorithm in this file.

## Integration Points

- Produces `locality_partitions`, which the later WPA/LTO partition stage consumes to drive final code placement.
- Uses `ipa_size_summaries` and call-graph profile counts to make partition-size and hotness decisions aligned with other IPA passes.
- Creates real call-graph clones with `cgraph_node::create_clone`, then notifies other subsystems through `symtab->call_cgraph_duplication_hooks`.
- Preserves `ipa_transforms_to_apply` on locality clones so earlier IPA decisions survive the extra cloning layer.
- Interacts with aliases, thunks, and inline clones so downstream materialization and code layout stages do not see disconnected partial graphs.

## Risks

- Clone-of-clone handling is intentionally restricted. The file documents unresolved correctness issues around cloning IPA-CP/SRA clones, signature remapping, and materialization, so future expansion here is risky.
- Correctness depends on `node->aux` being reused as partition membership state. Any concurrent or later pass expecting a different aux invariant during execution would conflict.
- Profile repair is subtle, especially for recursive nodes and externally visible nodes with implicit residual counts. Incorrect scaling can distort later inlining or partition placement decisions.
- Template-group heuristics rely on demangled names and hashed template suffixes, which are inherently approximate and may over-group unrelated functions with similar demangled structure.
- Redirectability depends on interposability and alias/thunk rewriting rules. A missed edge case here could create an invalid redirection even if the high-level partition plan looked sound.

## Test/Build Signals

- The file is dump-oriented:
  - `dump_file` traces cover partition selection, clone naming, redirected callers, recursive-edge repair, profile adjustments, and fallback-to-balanced behavior.
- Defensive checks include:
  - `gcc_assert`
  - `gcc_checking_assert`
  - explicit comments documenting currently unsupported clone scenarios
- Build/runtime gates are strong signals:
  - pass only runs when `flag_wpa` and `flag_ipa_reorder_for_locality` are both enabled
  - behavior is further shaped by `flag_lto_locality_cloning`, `flag_lto_locality_heuristics`, `param_max_locality_partition_size`, `param_lto_locality_frequency`, and `param_lto_locality_size`
- There are no selftests in this file; confidence mainly comes from LTO/WPA execution, dump inspection, and assertion-enabled builds.
