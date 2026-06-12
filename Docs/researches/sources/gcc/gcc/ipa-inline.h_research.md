# Research: sources/gcc/gcc/ipa-inline.h

## Purpose

`ipa-inline.h` is the small public interface for GCC's IPA inliner. It exposes cached edge-growth/time metadata, declares analysis and transform entry points implemented in companion files, and provides lightweight inline accessors that hide cache lookup details from the main inliner and related IPA passes.

## Important APIs and Data Structures

- Cache record type:
  - `class edge_growth_cache_entry`
  - fields: `time`, `nonspec_time`, `size`, `hints`
- Shared cache handle:
  - `extern fast_call_summary<edge_growth_cache_entry *, va_heap> *edge_growth_cache`
- Analysis declarations from `ipa-inline-analysis.cc`:
  - `estimate_size_after_inlining`
  - `estimate_growth`
  - `growth_positive_p`
  - `do_estimate_edge_size`
  - `do_estimate_edge_time`
  - `do_estimate_edge_hints`
  - `reset_node_cache`
  - `initialize_growth_caches`
  - `free_growth_caches`
- Decision/transform declarations from other translation units:
  - `early_inliner`
  - `inline_account_function_p`
  - `inline_call`
  - `inline_transform`
  - `clone_inlined_nodes`
- Shared counters and clone bookkeeping:
  - `ncalls_inlined`
  - `nfunctions_inlined`
  - `ipa_saved_clone_sources`
- Inline convenience accessors:
  - `estimate_edge_size`
  - `estimate_min_edge_growth`
  - `estimate_edge_growth`
  - `estimate_edge_time`
  - `estimate_edge_hints`

## Control Flow

- This header does not own a pass, but its inline functions define the hot-path lookup flow used by inliner code.
- `estimate_edge_size`, `estimate_edge_time`, and `estimate_edge_hints` follow the same pattern:
  - query `edge_growth_cache`
  - if the cache or entry is missing, fall back to the corresponding `do_estimate_*` routine
  - if the cached field is present, decode the stored sentinel-adjusted value and return it directly
- `estimate_min_edge_growth` and `estimate_edge_growth` combine cached or summary-derived callsite information with `ipa_call_summaries` and `ipa_fn_summaries` to estimate callee growth relative to the call statement being replaced.
- The declarations also define the flow boundary between:
  - summary computation in `ipa-inline-analysis.cc`
  - decision policy in `ipa-inline.cc`
  - call-graph/IR rewriting in `ipa-inline-transform.cc`

## Dependencies

- Relies on GCC IPA summary types being visible before inclusion:
  - `fast_call_summary`
  - `ipa_call_summaries`
  - `ipa_fn_summaries`
  - `function_summary`
- Uses core call graph types:
  - `cgraph_node`
  - `cgraph_edge`
- Uses `sreal` and `ipa_hints` for runtime/profitability estimates.
- The header assumes GCC's usual translation-unit environment rather than including all prerequisite headers itself.

## Integration Points

- Consumed directly by `ipa-inline.cc` for profitability and legality decisions.
- Used by transform code so inline rewriting and profitability accounting read the same cached estimates.
- Exposes cache lifecycle entry points (`initialize_growth_caches`, `reset_node_cache`, `free_growth_caches`) that other IPA passes can call when graph edits invalidate prior estimates.
- Shares counters and saved-clone metadata with broader inline-transform and clone-materialization code.

## Risks

- The accessor functions encode sentinels by storing some cached values offset from their semantic value (`size - (size > 0)`, `hints - 1`). Any caller that bypasses these helpers can misinterpret cached data.
- Correctness depends on the cache being invalidated when edges or nodes change. Stale `edge_growth_cache` entries would skew all downstream profitability decisions.
- Because this is a thin interface header, it is easy for implementation drift across `ipa-inline-analysis.cc`, `ipa-inline.cc`, and `ipa-inline-transform.cc` to create mismatched assumptions without obvious compile errors.

## Test/Build Signals

- The main build signal is linkage: this header declares cross-file entry points used by multiple IPA components, so missing or mismatched implementations will fail compilation or linking quickly.
- `estimate_min_edge_growth` and `estimate_edge_growth` contain `gcc_checking_assert`-backed assumptions through the summary objects they touch, which checking builds can surface when caller/callee summaries are inconsistent.
- There are no selftests or dump routines in the header itself; validation comes from the inliner passes that exercise these APIs.
