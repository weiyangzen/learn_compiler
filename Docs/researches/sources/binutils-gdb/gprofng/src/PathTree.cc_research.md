# Research: sources/binutils-gdb/gprofng/src/PathTree.cc

Source group: `group-000471-429faed3b5de`
Grouped report: `Docs/researches/groups/group-000471-429faed3b5de_research.md`

## `sources/binutils-gdb/gprofng/src/PathTree.cc`
- Purpose: builds and queries the core call/path aggregation tree used by gprofng views. It ingests experiment packets, maps stack records or index expressions to `PathTree::Node`s, accumulates metric values into per-node slots, and later derives `Hist_data`, caller/callee views, leak/allocation call stacks, and flame-chart-oriented function trees.
- Important symbols:
  - `construct`/`init`/`fini`/`reset` manage lifecycle, phase changes, and incremental experiment ingestion.
  - `new_Node`, `find_path`, `find_desc_node`, `find_in_desc_htable` build tree structure.
  - `process_packets` scans `DataView` rows, filters metrics by packet type and metric expressions, and propagates metric values from leaf path to ancestors.
  - `compute_metrics` is the main readout path; it dispatches to `get_metrics`, `get_clr_metrics`, `get_cle_metrics`, `get_self_metrics` depending on `Hist_data::Mode`.
  - `ftree_*` builds a function-normalized mirror tree for flame charts.
  - `get_cstack_data`/`get_cstack_list` export leaf call stacks for leak/allocation reports.
- Dependencies: tightly coupled to `DbeView`, `DbeSession`, `Experiment`, `DataView`, `MetricList`/`Metric`, `Expression`, `CallStack`, `Hist_data`, `Function`/`Module`/`LoadObject`, `IndexObject`, `Emsgqueue`, and custom `Vector`/`Map` containers.
- Integration role: this is the bridge between raw sampled/event packets and nearly every aggregated call-path presentation. It also respects view mode, OpenMP internal trees, compare-mode object remapping, load-object visibility, and dynamically defined index spaces.
- Risks:
  - Heavy manual memory management: chunked node arrays, slot arrays, descendant vectors, and raw queue ownership make correctness fragile.
  - `allocate_slots` uses `delete` instead of `delete[]` for arrays allocated with `new[]`, which is visible UB/memory-corruption risk.
  - `process_packets` mutates metric condition specs for HWC metrics at runtime, so shared `Metric` objects may carry side effects across uses.
  - `compute_metrics` has intricate subtype/type conversions; the `VT_DOUBLE` total path uses `total.ll` in the `VT_ULLONG` branch, which looks suspicious.
  - Event reporting has at least one obvious copy/paste issue: deadlock packets are logged as `"race access events"`.
- Study notes:
  - Tree nodes store `instr` as a generic `Histable*`; the meaning is normalized later by `get_hist_obj`.
  - Inclusive/exclusive semantics are enforced during readout, not during ingestion.
  - `find_in_desc_htable` is only used for index-expression mode, where root descendants are hashed by `Histable::id`.
  - `fn_map` is a reverse index from `Function*` to linked lists of node indices and underpins many “by function” queries.
