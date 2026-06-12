# Research: sources/gcc/gcc/analyzer/store.cc

## Purpose
`store.cc` implements the GCC analyzer's region-based memory store. It provides the operational behavior behind the declarations in `store.h`: tracking bindings from regions to symbolic values, splitting memory into base-region clusters, handling partial overwrites, alias-driven invalidation, call-summary replay, canonicalization, and debug/selftest utilities.

## Important APIs/Data Structures
- `uncertainty_t`: transient tracker for svalues that may still be live or bound after conservative invalidation.
- `binding_key`, `concrete_binding`, `symbolic_binding`: normalized keys for addressing memory either by concrete bit ranges or symbolic regions.
- `bit_range` and `byte_range`: offset/size helpers with containment, overlap, truncation, and conversion logic used heavily during partial overwrites.
- `concrete_binding_map`: ordered `std::map<bit_range, const svalue *>` for non-overlapping concrete slices; supports constructor expansion and overlap surgery.
- `binding_map`: combines concrete bindings with at most one symbolic binding, plus iterators, hashing, JSON/tree dumping, and overlap removal.
- `binding_cluster`: per-base-region storage unit with `m_map`, `m_escaped`, and `m_touched`; exposes bind/clobber/fill/query/merge/unknown-call behavior.
- `store`: top-level `hash_map<const region *, binding_cluster *>` plus `m_called_unknown_fn`; drives writes, alias invalidation, merge, escape tracking, call-summary replay, and loop replay fixups.
- `store_manager`: interns binding-key objects through consolidation maps and exposes access to the owning `region_model_manager`.

## Control Flow
- Basic binding path: `store::set_value` removes overlapping bindings for the destination, simplifies casted svalues when safe, binds into the destination cluster when trackable, then scans other clusters for possible aliasing and invalidates them with `mark_region_as_unknown`.
- Partial overwrite handling flows through `binding_map::remove_overlapping_bindings` and `concrete_binding_map::remove_overlapping_binding`, which delete old bindings and synthesize prefix/suffix sub-svalues with `extract_bit_range`.
- Cluster lookup path is layered: `binding_cluster::get_binding` checks exact keys, `get_binding_recursive` walks parent regions and constructs sub-svalues, `get_any_binding` falls back to touched/unknown behavior or compound reconstruction via `maybe_get_compound_binding`.
- Compound writes are unpacked by `binding_cluster::bind_compound_sval`; constructor literals are expanded by `concrete_binding_map::apply_ctor_to_region` and helper routines for fields, indices, ranges, and raw-data constructors.
- Merge path: `store::can_merge_p` unions base regions across two stores, then `binding_cluster::can_merge_p` merges per-key values, promotes missing-side bindings to unknown, rejects unmergeable svalues or overlapping concrete results, and collapses mixed symbolic/concrete results into touched clusters.
- Unknown external effects are modeled by `store::on_unknown_fncall` and `binding_cluster::on_unknown_fncall`, which conjure replacement svalues for escaped clusters and mark the whole store as having called unknown code.
- Replay/repair flows include `store::loop_replay_fixup` for widening-sensitive path replay and `store::replay_call_summary` / `replay_call_summary_cluster` for projecting summary-store effects back into caller state.

## Dependencies
- GCC analyzer core: `analyzer/common.h`, `analyzer/store.h`, `analyzer/region-model.h`, `analyzer/supergraph.h`, `analyzer/call-summary.h`, `analyzer/analyzer-logging.h`.
- GCC infrastructure: `ordered-hash-map.h`, `cfg.h`, `sbitmap.h`, `stor-layout.h`.
- Diagnostics/debug UI: `text-art/tree-widget.h`, JSON support, pretty printers.
- Selftest harness: `analyzer/analyzer-selftests.h`.
- Heavily relies on analyzer-side types not defined here: `region`, `svalue`, `compound_svalue`, `region_model_manager`, `model_merger`, `call_summary_replay`, `conjured_purge`, `path_var`, and `visitor`.

## Integration Points
- `region_model` is the primary client: it uses `store` to represent memory state, asks `store_manager` for canonical binding keys, and supplies alias/context information to `store::set_value`.
- Supergraph/exploded-graph execution depends on store mergeability, canonicalization, and replay behavior to control path explosion and feasibility checking.
- Call summarization uses `replay_call_summary` to map summary regions/svalues back into caller regions across function boundaries.
- Leak/escape analysis depends on `uncertainty_t`, `maybe_live_values`, and `mark_as_escaped` to avoid false positives when bindings are conservatively dropped.
- Debugging/reporting paths use `dump_to_pp`, `to_json`, and text-art widget generation.

## Risks
- Alias handling is deliberately conservative. When symbolic bases are involved, `always_overlap` can wipe large parts of state and reduce precision.
- `binding_map` allows at most one symbolic binding and no simultaneous concrete+symbolic bindings; merges that violate this collapse to a touched cluster, which trades precision for safety.
- `maybe_get_compound_binding` reconstructs values with repeated overlap surgery and can fail on symbolic offsets or unsupported shapes, leaving callers with less precise fallbacks.
- Store equality/hash depend on canonicalized binding structure rather than semantic equivalence; missed canonicalization can increase state duplication.
- Replay and summary conversion paths rely on successful region/svalue translation; failed conversion degrades to unknowns and may hide useful facts.

## Test/Build Signals
- Compiled only when `ENABLE_ANALYZER` is enabled.
- Timed with `TV_ANALYZER_SUPERGRAPH_*` consumers indirectly and analyzer pass infrastructure, but `store.cc` itself has no dedicated timevar.
- Contains `CHECKING_P` selftests for `bit_range::intersects_p`, `bit_range::from_mask`, `concrete_binding::overlaps_p`, and basic `binding_map` assignment behavior in `analyzer_store_cc_tests()`.
- Includes extensive debug dumps, JSON exporters, and validation assertions (`validate`, overlap assertions, merge assertions) that act as runtime consistency signals in checking builds.
