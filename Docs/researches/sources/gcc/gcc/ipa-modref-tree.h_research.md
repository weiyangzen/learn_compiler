# Research: sources/gcc/gcc/ipa-modref-tree.h

## Purpose

`ipa-modref-tree.h` defines the data model for GCC's interprocedural modref summaries. It represents memory effects as a bounded three-level decision tree keyed by base alias set, ref alias set, and parameter-relative access information, with APIs for insertion, merging, collapse, cleanup, parameter remapping, and global-memory detection. The design intentionally trades precision for bounded size so IPA dataflow remains finite and streamable through LTO.

## Important APIs and Data Structures

- Special parameter markers:
  - `enum modref_special_parms`
  - `MODREF_UNKNOWN_PARM`
  - `MODREF_STATIC_CHAIN_PARM`
  - `MODREF_RETSLOT_PARM`
  - `MODREF_GLOBAL_MEMORY_PARM`
  - `MODREF_LOCAL_MEMORY_PARM`
- Access leaf:
  - `struct modref_access_node`
  - fields: `offset`, `size`, `max_size`, `parm_offset`, `parm_index`, `parm_offset_known`, `adjustments`
  - methods: `useful_p`, `useful_for_kill_p`, `dump`, `operator==`, `range_info_useful_p`, `get_call_arg`, `get_ao_ref`, `stream_out`, `stream_in`, `insert`, `insert_kill`
  - sentinel value: `unspecified_modref_access_node`
- Ref-level node:
  - `template <typename T> struct modref_ref_node`
  - fields: `ref`, `every_access`, `accesses`
  - methods: `collapse`, `insert_access`
- Base-level node:
  - `template <typename T> struct modref_base_node`
  - fields: `base`, `refs`, `every_ref`
  - methods: `search`, `insert_ref`, `collapse`
- Parameter mapping helper:
  - `struct modref_parm_map`
- Whole-tree container:
  - `template <typename T> struct modref_tree`
  - fields: `bases`, `every_base`
  - methods:
    - `insert_base`
    - `insert(...)` overloads
    - `cleanup`
    - `merge(...)` overloads
    - `copy_from`
    - `search`
    - `global_access_p`
    - `create_ggc`
    - `collapse`
    - destructor
    - `remap_params`
- Manual GTY/GC hooks declared at the end for `modref_tree`, `modref_base_node`, and `modref_ref_node`.

## Control Flow

- Summary representation:
  - A `modref_tree<T>` starts at bases, descends through refs, and ends in one or more `modref_access_node` records.
  - Each level has an `every_*` collapse flag (`every_base`, `every_ref`, `every_access`) used when precision has been dropped and the remaining summary must conservatively match everything below that point.
- Insertion path:
  - `modref_tree::insert` first rejects paradoxical or zero-size ranges, then collapses immediately if no useful base/ref/access information exists.
  - It inserts or reuses the base node with `insert_base`, optionally degrading non-zero bases to `ref` or `0` when `param_modref_max_bases` is exceeded.
  - It then inserts or reuses the ref node with `insert_ref`, optionally degrading extra refs to `0` when `param_modref_max_refs` is exceeded.
  - Finally `modref_ref_node::insert_access` inserts or merges the leaf access, and if `param_modref_max_accesses` is exceeded it collapses that ref level.
- Merge path:
  - `modref_tree::merge` walks another tree base-by-base and ref-by-ref, mapping callee parameter indices into caller space through `modref_parm_map` when requested.
  - For self-recursive merging it first copies the tree to avoid mutating the source while iterating it.
  - It can optionally promote unknown accesses to global-memory accesses and can collapse whole bases/refs when the incoming summary is already collapsed.
- Cleanup/remapping path:
  - `cleanup` prunes branches that no longer carry useful information.
  - `remap_params` rewrites parameter indices after signature changes, turning out-of-range references into `MODREF_UNKNOWN_PARM`.
  - `copy_from` is implemented as an unlimited merge so cloning/copying reuses the same insertion semantics.
- Query path:
  - `search` finds a base node by key.
  - `global_access_p` answers whether the tree contains any effect that escapes to unknown or global memory.
  - `create_ggc` allocates a GGC-managed instance with no destructor registration because the tree explicitly calls destructors through `ggc_delete`.

## Dependencies

- Depends on many GCC core types being available before inclusion:
  - `tree`
  - `gcall`
  - `ao_ref`
  - `poly_int64`
  - `vec`
  - GGC allocation helpers
- Relies on GCC option/parameter infrastructure through `opt_for_fn` and the modref limit params:
  - `param_modref_max_bases`
  - `param_modref_max_refs`
  - `param_modref_max_accesses`
  - `param_modref_max_adjustments`
- Designed for integration with LTO and GC, so it declares streaming and GTY/marking hooks without owning their implementations.

## Integration Points

- Forms the central container type used by the higher-level IPA modref pass for per-function load/store summaries.
- Encodes enough parameter-relative detail for call-site reasoning and call-summary merging across caller/callee boundaries.
- Its `merge` overloads are explicitly designed for inlining and interprocedural propagation, where callee parameter numbers must be translated into caller-space references.
- `stream_out`/`stream_in` and the declared GTY hooks make the structure compatible with GCC's LTO serialization and garbage collection subsystems.

## Risks

- The whole design depends on bounded imprecision. Limits on bases, refs, accesses, and adjustment counts deliberately trigger collapse or information loss; aggressive tuning can reduce precision sharply, while relaxed tuning can increase compile-time and memory cost.
- The special negative parameter ids have distinct meanings. Mishandling `MODREF_GLOBAL_MEMORY_PARM`, `MODREF_RETSLOT_PARM`, or `MODREF_LOCAL_MEMORY_PARM` would blur correctness boundaries between escaping memory, return slots, and removable local references.
- Collapse flags (`every_base`, `every_ref`, `every_access`) are semantically powerful. Accidentally preserving children after collapse or failing to collapse when needed would invalidate alias conclusions.
- Because the tree is templated over base/ref key type, the GC and PCH hooks must remain synchronized for both integer alias sets and streamed tree-node pointers.

## Test/Build Signals

- The header embeds several internal consistency checks in API bodies:
  - `gcc_checking_assert` around special-parameter validity, paradoxical ranges, and access assumptions
- Many APIs emit `dump_file` diagnostics when limits force collapse or precision loss, which is a useful runtime signal in dumping builds.
- Build-time integration signals include:
  - required GTY/GC declarations at the end of the file
  - explicit GGC allocation via `create_ggc`
  - parameterized insertion/merge overloads tied to per-function option values
- The associated implementation file adds checking-only selftests, so this header's most important validation comes from those selftests plus assertion-enabled modref pass runs.
