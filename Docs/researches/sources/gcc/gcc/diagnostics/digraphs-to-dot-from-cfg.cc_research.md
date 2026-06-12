# Research: sources/gcc/gcc/diagnostics/digraphs-to-dot-from-cfg.cc

## Purpose
Specializes generic diagnostics digraph-to-dot conversion for control-flow graphs encoded with GCC’s custom SARIF CFG properties.

## Important APIs/Data Structures
Defines `converter_from_cfg`, a subclass of `digraphs::to_dot::converter`. It customizes `make_dot_graph_from_diagnostic_graph`, `add_any_subgraph_attrs`, `add_any_node_attrs`, and `add_any_edge_attrs`. It interprets property namespaces from `custom_sarif_properties::cfg` for loop, basic-block, and edge metadata.

## Control Flow
The converter first delegates to the generic converter, then patches layout by adding an invisible entry-to-exit edge. It decorates loop subgraphs, turns basic blocks into either special entry/exit diamonds or HTML-table labels containing GIMPLE/RTL rows, and styles edges based on flags such as `FAKE`, `DFS_BACK`, `TRUE_VALUE`, `FALSE_VALUE`, and `ABNORMAL`.

## Dependencies
Uses Graphviz AST classes, XML/XML-printer helpers for table labels, `diagnostics/digraphs.h`, `diagnostics/digraphs-to-dot.h`, SARIF property definitions, and selftest infrastructure includes.

## Integration Points
Selected indirectly by `converter::make` in `digraphs-to-dot.cc` when a graph’s kind is `"cfg"`. This is the diagnostics path from structured CFG graphs to human-viewable `.dot` output.

## Risks
It assumes property bags are present and well-formed for CFG graphs; malformed or partial property data can degrade styling or trigger null-sensitive paths like edge-flag iteration. The presentation logic is tightly coupled to custom property names.

## Test/Build Signals
No dedicated selftests are present here. Confidence comes from generic digraph tests plus any higher-level CFG visualization tests that exercise graph kind `"cfg"`.
