# Research: sources/gcc/gcc/diagnostics/digraphs-to-dot.h

## Purpose
Declares the dot-conversion abstraction layer for diagnostics digraphs, including the factory used to pick specialized converters.

## Important APIs/Data Structures
Defines aliases `digraph`, `digraph_node`, and `digraph_edge`, then declares class `converter` with factory `make`, graph/node/edge conversion methods, ID helpers, `has_edges_p`, and virtual attribute hooks. It also declares `make_converter_from_cfg()`.

## Control Flow
Users ask the factory for a converter based on graph metadata, then call `make_dot_graph_from_diagnostic_graph`. Subclasses override only the decoration hooks or whole-graph conversion when needed.

## Dependencies
Depends on `diagnostics/digraphs.h`, `graphviz.h`, and standard library container types used in private members.

## Integration Points
Included by both generic and CFG-specific conversion implementations, and indirectly used by `digraph::make_dot_graph`.

## Risks
Private state tracks nodes-with-edges and a node-to-dot-statement map, so reusing one converter instance across unrelated conversions would be unsafe unless the implementation explicitly resets state. The header does not promise such reuse semantics.

## Test/Build Signals
No direct tests here. Behavior is validated through `digraphs.cc` selftests and any downstream dot-print comparisons.
