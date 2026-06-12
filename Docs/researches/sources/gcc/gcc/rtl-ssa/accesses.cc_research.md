# Research: sources/gcc/gcc/rtl-ssa/accesses.cc

## Purpose
`rtl-ssa/accesses.cc` is the main implementation of RTL SSA access bookkeeping. It defines how resources, defs, uses, clobbers, grouped clobbers, and their search structures are printed, linked, inserted, removed, merged, and queried inside `function_info`. In practice, this file is the mutable storage engine behind the higher-level RTL SSA API.

## Important APIs/Data Structures
- Printing/debugging methods for:
  - `resource_info`
  - `access_info`
  - `use_info`
  - `def_info`
  - `set_info`
  - `phi_info`
  - `clobber_info`
  - `clobber_group`
  - top-level `pp_*`, `dump`, and `debug` helpers
- Clobber-group maintenance:
  - `clobber_info::recompute_group`
  - `clobber_group::prev_clobber`
  - `clobber_group::next_clobber`
  - `clobber_group::lookup_clobber`
- Definition management in `function_info`:
  - `need_clobber_group`
  - `need_def_node`
  - `need_def_splay_tree`
  - `find_def`
  - `append_def`
  - `add_def`
  - `remove_def`
  - `insert_def_before`
  - `insert_def_after`
  - `remove_def_from_list`
  - `add_clobber`
  - `remove_clobber`
  - `prepend_clobber_to_group`
  - `append_clobber_to_group`
  - `merge_clobber_groups`
  - `split_clobber_group`
- Use management in `function_info`:
  - `need_use_splay_tree`
  - `find_use`
  - `insert_use_before`
  - `insert_use_after`
  - `add_use`
  - `remove_use`
  - `reparent_use`
- Availability/change helpers:
  - `insert_temp_clobber`
  - `remains_available_at_insn`
  - `remains_available_on_exit`
  - `make_use_available`
  - `make_uses_available`
  - `create_set`
  - `create_use`
- Array algorithms exported to header wrappers:
  - `merge_access_arrays_base`
  - `insert_access_base`
  - `remove_uses_of_def`
  - `remove_note_accesses_base`
  - `accesses_reference_same_resource`
  - `insn_clobbers_resources`
- Search primitives:
  - `lookup_def`
  - `lookup_clobber`
  - `lookup_use`

## Control Flow
The file revolves around two linked representations for each resource:
1. an ordered doubly linked def/use list
2. an optional splay tree built lazily for faster search when list-only updates stop being cheap

For definitions, `function_info::add_def` chooses among several paths:
- append/prepend outside the current range
- pure insertion near a located neighbor
- special handling when a new definition lands inside a `clobber_group`

Grouped clobbers are the central complication. Neighboring clobbers for the same resource are represented as a `clobber_group` so that the splay tree contains disjoint live ranges rather than one node per overlapping clobber. Adding a set inside such a range splits the group; removing an intervening set can merge adjacent clobber groups back together. Group membership can become stale after tree surgery, so `clobber_info::recompute_group` and lazy updates repair it on demand.

For uses, `add_use` maintains a single ordered list that distinguishes phi uses, nondebug insn uses, and debug insn uses. It uses cheap list insertion when the new use clearly belongs at one end of the relevant subsequence, and otherwise falls back to a lazily built use splay tree searched by `lookup_use`. `remove_use` updates both structures and preserves the cached `last_nondebug_insn_use` invariant.

`find_def` and `find_use` are the main query entry points. They first try boundary checks against the first and last element, then build/use splay trees for interior searches. Search results encode both the located node and the relative comparison result, allowing callers to distinguish exact matches from insertion points.

The availability helpers are used by transformation code that wants to preserve SSA form while moving instructions. `make_use_available` checks whether an existing definition dominates a new block head; if not, and a single-predecessor edge permits it, the function creates temporary degenerate phi nodes and temporary uses in a scratch obstack. That gives change-building code a speculative representation it can later commit or discard.

At the bottom, the file implements array-level merge/insert/filter helpers and clobber checks that the header templates wrap.

## Dependencies
- Includes the umbrella `rtl-ssa.h` plus private internals headers `rtl-ssa/internals.h` and `rtl-ssa/internals.inl`.
- Depends on GCC backend/RTL state such as `reg_names`, `GET_MODE_NAME`, `insn_callee_abi`, `df.h`, and pretty-printer facilities.
- Uses obstack-backed allocation patterns and splay-tree utilities defined elsewhere in RTL SSA.
- Assumes comparison and ordering semantics on `insn_info` objects (`compare_with`, debug-insn ordering, basic-block/EBB membership).

## Integration Points
- This file is the implementation side of the public helpers declared or wrapped in `rtl-ssa/access-utils.h`.
- `function_info` methods here are consumed by RTL SSA change construction, movement, block/insn modeling, and predicate utilities included through `rtl-ssa.h`.
- Debug-printing hooks (`pp_*`, `dump`, `debug`) provide the primary observability layer for the subsystem.
- Temporary-object creation (`allocate_temp`, `change_alloc`) ties directly into speculative transformation workflows that use obstacks for rollback-friendly edits.

## Risks
- The subsystem relies on many intertwined invariants: sorted-by-insn def lists, grouped-clobber range partitioning, debug/nondebug use ordering, and synchronization between lists and splay trees. A bug in one update path can corrupt search results far from the mutation site.
- Lazy construction and lazy group repair improve cost but make correctness reasoning harder; stale tree roots or stale group pointers are handled deliberately, but only if every mutation path honors the protocol.
- The temporary-object paths mix committed and speculative state. Incorrect lifetime handling around obstacks or mistaken promotion of temporary nodes could lead to dangling references or malformed SSA.
- `insn_clobbers_resources` models call clobbers only for hard-register accesses and ABI-visible clobbers; consumers needing finer memory alias reasoning must look elsewhere.

## Test/Build Signals
- The file is full of `gcc_checking_assert` and `gcc_assert` checks that encode core structural invariants for links, ordering, group membership, and lookup expectations.
- Build integration is through the RTL SSA subsystem rather than a standalone pass; successful compilation of `rtl-ssa.h` consumers is a strong signal.
- Extensive pretty-printer and `debug` support suggests expected debugging of complex invariants during development.
- There are no selftests in this file; validation primarily comes from RTL SSA users exercising insertion/removal/movement paths under checking builds.
