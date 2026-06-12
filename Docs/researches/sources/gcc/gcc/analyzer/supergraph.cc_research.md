# Research: sources/gcc/gcc/analyzer/supergraph.cc

## Purpose
`supergraph.cc` builds and renders the analyzer supergraph: a digraph spanning all GIMPLE-bodied functions where nodes represent points within basic blocks and edges represent statement execution or CFG transitions. Despite the historical name, this file now builds an intraprocedural graph across all functions, not explicit callgraph edges.

## Important APIs/Data Structures
- `get_ultimate_function_for_cgraph_edge`: resolves callgraph alias targets to real functions.
- `saved_uids`: temporarily rewrites `gimple::uid` values to globally unique IDs during analysis and restores them in the `supergraph` destructor.
- `supergraph` core methods:
  - constructor/destructor
  - `populate_for_basic_block`
  - `add_sedges_for_cfg_edge`
  - dot/JSON dump helpers
  - `add_node`, `delete_nodes`
- `supernode`: stores function, basic block, locations, label, preserve flag, state-merger flag, and unique IDs; knows how to emit dot/JSON.
- `superedge`: stores source/destination, optional `operation`, and optional backing CFG edge; handles dot labels, preserve checks, and bulk-merge support.
- Per-graph maps:
  - `m_bb_to_initial_node`, `m_bb_to_final_node`
  - `m_node_for_stmt`
  - `m_edges_for_phis`
  - `m_function_to_num_snodes`

## Control Flow
- Constructor runs in two passes under `TV_ANALYZER_SUPERGRAPH_CREATION`.
- First pass over all functions:
  - enters function context and marks DFS back edges;
  - calls `populate_for_basic_block` for every basic block;
  - records the terminating control-flow statement for blocks that end with one;
  - tracks the number of supernodes created per function.
- `populate_for_basic_block`:
  - creates the initial node for the BB and seeds location heuristics for entry/exit/empty blocks;
  - marks that initial node as a state-merger node;
  - iterates statements, assigning each to the current node, making statement UIDs globally unique, preserving labels, and splitting off a new node after each non-control-flow statement;
  - converts statements to analyzer `operation` subclasses (`gasm_op`, `gassign_op`, `call_and_return_op`, `predict_op`, `resx_op`, `greturn_op`) and connects nodes with statement edges;
  - stops before the final control-flow statement so control-flow operations can instead be modeled on CFG edges.
- Second constructor pass iterates CFG successors from each final BB node and calls `add_sedges_for_cfg_edge`.
- `add_sedges_for_cfg_edge`:
  - builds edge operations for `GIMPLE_COND`, `GIMPLE_EH_DISPATCH`, `GIMPLE_GOTO`, and `GIMPLE_SWITCH`;
  - ignores abnormal CFG edges without explicit supported operations;
  - inserts extra preserve/state-merger nodes before join points;
  - inserts phi edges via `phis_for_edge_op::maybe_make`;
  - records phi-handling edges in `m_edges_for_phis`.
- Dumping flow groups nodes by function and optionally by basic block/loop nest, then emits all edges with CFG-style coloring and labels.

## Dependencies
- GCC core headers: `timevar.h`, `gimple-pretty-print.h`, `ordered-hash-map.h`, `options.h`, `cgraph.h`, `cfg.h`, `digraph.h`, `tree-cfg.h`, `cfganal.h`, `except.h`.
- Diagnostics: `diagnostics/file-cache.h`.
- Analyzer headers: `analyzer/supergraph.h`, `analyzer/analyzer-logging.h`, `analyzer/region-model.h`, `analyzer/exploded-graph.h`.
- Depends on many analyzer `operation` subclasses and helpers declared elsewhere, especially from `analyzer/ops.h`.

## Integration Points
- Serves as the structural backbone for the analyzer's exploded graph; later passes consume `supernode`, `superedge`, and per-statement mappings.
- `fixup_locations`, `simplify`, and `sort_nodes` are declared in `supergraph.h` and implemented in sibling files, making this file the construction hub for later transformation passes.
- Dot and JSON exports integrate with diagnostics, debugging, and tooling around analyzer graph inspection.
- `saved_uids` exists specifically to avoid disturbing LTO/WPA/LTRANS interactions, so the file is coupled to GCC's broader compilation pipeline.

## Risks
- Statement splitting and CFG-edge modeling are tightly coupled to the expected subset of GIMPLE codes; unexpected statement kinds trigger `internal_error` or `gcc_unreachable`.
- UID rewriting is a workaround around LTO behavior. If restore ordering or clone handling changes, subtle compiler-pipeline regressions are possible.
- Join-point insertion and phi-edge decomposition increase graph size; if later simplification/sorting assumptions drift, state-merging behavior can change materially.
- Location assignment is heuristic for empty blocks and labels, leaving some nodes dependent on the later fixup pass.

## Test/Build Signals
- Compiled only when `ENABLE_ANALYZER` is enabled.
- Timed under `TV_ANALYZER_SUPERGRAPH_CREATION`.
- Emits rich logs, dot dumps, JSON dumps, and per-function supernode statistics used by later simplification diagnostics.
- No file-local selftests in this source; validation is primarily via analyzer execution, visualization, and downstream consumers such as the exploded graph.
