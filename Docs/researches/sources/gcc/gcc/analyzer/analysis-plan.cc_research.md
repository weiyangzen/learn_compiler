# Research: sources/gcc/gcc/analyzer/analysis-plan.cc

## Purpose
`analysis-plan.cc` implements a small planning policy object for `-fanalyzer`. It decides function ordering and whether a call should use a summary or full call/return exploration, based on callgraph position, command-line options, and function complexity.

## Important APIs/Data Structures
- `analysis_plan`
  - constructor `analysis_plan(const supergraph &, logger *)`
  - destructor
  - `cmp_function(function *, function *) const`
  - `use_summary_p(const cgraph_edge *) const`
- Internal state:
  - `m_sg` reference to the analyzer supergraph
  - `m_cgraph_node_postorder`
  - `m_num_cgraph_nodes`
  - `m_index_by_uid`

## Control Flow
- The constructor:
  - starts a logging/timevar scope,
  - computes a reverse-postorder over the callgraph with `ipa_reverse_postorder`,
  - optionally logs the resulting order,
  - fills `m_index_by_uid` so later queries can compare functions in O(1).
- `cmp_function` maps both functions to `cgraph_node`s, looks up their postorder indices, and returns `idx_b - idx_a`, effectively preferring functions that should be summarized earlier.
- `use_summary_p` applies a sequence of gates:
  - disable summaries if `flag_analyzer_call_summaries` is off,
  - reject missing or incomplete callgraph edges,
  - count caller sites and reject single-call-site callees,
  - reject callees with fewer than `param_analyzer_min_snodes_for_call_summary` supernodes,
  - otherwise allow summary use.

## Dependencies
- Analyzer support from `analysis-plan.h`, `supergraph.h`, and `analyzer-logging.h`.
- GCC infrastructure from `timevar.h`, `options.h`, `cgraph.h`, `cfg.h`, `gimple-iterator.h`, `ipa-utils.h`, and `digraph.h`.

## Integration Points
- Intended to be consulted by analyzer worklists and call handling logic when prioritizing interprocedural exploration.
- Couples summary policy to the `supergraph` by measuring per-function supernode counts.
- Uses callgraph UIDs and reverse postorder, so it integrates closely with GCC IPA/cgraph infrastructure.

## Risks
- Call-site counting is recomputed each query with a TODO comment noting inefficiency.
- Summary decisions are heuristic and global; they may become suboptimal if workload characteristics change.
- `cmp_function` assumes all queried functions correspond to populated `m_index_by_uid` entries; unexpected alias or missing-node situations would be fragile.
- `ultimate_alias_target()` is reached through a `const_cast`, explicitly marked as a TODO, which is a small maintainability smell.

## Test/Build Signals
- Entire implementation is gated by `#if ENABLE_ANALYZER`.
- Uses `auto_timevar TV_ANALYZER_PLAN` and optional logger output for observability.
- Contains `gcc_assert` validating callgraph-size assumptions.
- No file-local selftests; verification likely occurs through analyzer behavior and regression tests.
