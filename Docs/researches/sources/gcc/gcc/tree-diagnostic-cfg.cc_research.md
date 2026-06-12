# Research: sources/gcc/gcc/tree-diagnostic-cfg.cc

## Purpose
This file turns GCC control-flow graphs into diagnostic digraph payloads that can be attached to diagnostic sinks, primarily SARIF-capable sinks. It bridges compiler CFG state (`function`, `basic_block`, `edge`, loop metadata) into the newer `diagnostics::digraphs` model and subscribes to pass lifecycle events so graphs are captured after individual passes.

## Important APIs/Data Structures
- `cfg_diagnostic_digraph` inherits `lazily_created<diagnostics::digraphs::digraph>` so CFG materialization is deferred until the sink actually needs the graph.
- `bb_to_node_map` is a `std::map<basic_block, diagnostics::digraphs::node *>` used to connect emitted block nodes to later edge creation.
- `diagnostics::digraphs::digraph`, `node`, and `edge` carry graph structure plus SARIF-compatible property bags.
- `custom_sarif_properties::cfg::{graph,node,edge,loop}` keys define stable metadata such as pass name, pass number, block kind, loop depth, edge flags, and branch probability.
- `compiler_capture_cfgs` is a `diagnostics::sink::extension` that installs a `pass_events::subscriber`.

## Control Flow
- `compiler_extension_factory::make_cfg_extension` creates `compiler_capture_cfgs` for a sink.
- The extension subscribes to `g->get_channels().pass_events_channel`.
- On each `after_pass` event, the subscriber filters to real functions with CFGs and a positive `static_pass_number`.
- `report_digraph_for_logical_location` is called with a lazy `cfg_diagnostic_digraph` plus the function logical-location key.
- `cfg_diagnostic_digraph::create_object` initializes graph metadata, then delegates to `add_cluster_for_function`.
- `add_cluster_for_function` builds one top-level function cluster, emits block nodes first, then emits CFG edges.
- Node emission prefers loop-aware hierarchy through `add_cfg_nodes_for_loop`; if loop structures are unavailable it falls back to reverse-postorder via `add_cfg_nodes_no_loops`.
- Edge emission preserves and restores preexisting `EDGE_DFS_BACK` bits around `mark_dfs_back_edges`, avoiding permanent mutation of compiler CFG flags while still emitting accurate back-edge information.

## Dependencies
- Diagnostic infrastructure: `diagnostics/digraphs.h`, `diagnostics/sink.h`, `diagnostics/dumping.h`.
- Compiler pass/event infrastructure: `tree-pass.h`, `topics/pass-events.h`, `channels.h`, `context.h`.
- CFG and loop analysis: `basic-block.h`, `cfg.h`, `cfghooks.h`, `cfganal.h`, `cfgloop.h`, `graph.h`.
- Tree-specific diagnostic helpers: `tree-diagnostic-sink-extensions.h`, `tree-logical-location.h`.
- SARIF property schema: `custom-sarif-properties/cfg.h`.

## Integration Points
- Activated indirectly through `gcc_extension_factory::singleton`, which is set in `tree_diagnostics_defaults` from `tree-diagnostic.cc`.
- Consumes GCC global compiler context (`g`, `cfun`) and assumes some loop helpers only work when the queried function is the current function.
- Uses `dump_bb_as_sarif_properties` to enrich each emitted basic-block node with compiler CFG details rather than reimplementing block serialization here.

## Risks
- Loop-aware emission has an explicit caveat that loop/dominance APIs depend on `fun == cfun`; non-current functions degrade to a flatter ordering.
- Edge emission asserts that every CFG endpoint has a corresponding node. If node generation and CFG mutation ever get out of sync, this code will fail hard.
- The file intentionally suppresses `-Wformat-diag` warnings around pretty-printer formatting, so malformed diagnostic-style strings could be easier to miss.
- The event subscriber records a graph after every qualifying pass, which can create high volume and memory pressure for large compilations or sinks that retain all graphs.

## Test/Build Signals
- Build signal: the file defines `compiler_extension_factory::make_cfg_extension`, so link success requires the declaration in `tree-diagnostic-sink-extensions.h` and the sink extension ABI to remain aligned.
- Runtime signal: graphs only appear when a diagnostic sink requests/accepts CFG extensions and pass events are flowing through the global channels object.
- Structural signal: presence of pass-name and pass-number metadata indicates the extension is expected to be consumed by post-processing tooling rather than just ad hoc debugging output.
