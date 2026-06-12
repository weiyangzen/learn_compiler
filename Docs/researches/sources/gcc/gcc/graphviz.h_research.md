# Research: sources/gcc/gcc/graphviz.h

## Purpose
This header declares GCC's in-memory AST for the Graphviz DOT language, plus helper writers for emitting DOT and Graphviz HTML-like labels. It provides a typed alternative to hand-written DOT strings.

## Important APIs/Data Structures
- `dot::writer`: minimal pretty-printer-backed writer with indentation control and character/string/newline primitives.
- Base class `dot::ast_node` with virtual `print` and `dump`.
- DOT syntax model:
  - `dot::id`
  - `dot::kv_pair`
  - `dot::attr_list`
  - `dot::stmt_list`
  - `dot::graph`
  - statement hierarchy: `stmt`, `stmt_with_attr_list`, `node_stmt`, `attr_stmt`, `kv_stmt`, `edge_stmt`, `subgraph`
  - `compass_pt`, `port`, `node_id`
- Utility API:
  - `dot::id::is_identifier_p`
  - `get_compass_pt_from_string`
  - `make_svg_from_graph`
- `graphviz_out`: concrete convenience writer layered on top of `dot::writer` for HTML-like row/cell output.

## Control Flow
This file is declarative, but it establishes the printing protocol used by `graphviz.cc`: each node is responsible for rendering itself through `print (writer&) const`. `graph` owns a `stmt_list`, which owns polymorphic `stmt` instances. Nodes with optional components such as `port` and `node_id` model those options using `std::unique_ptr` members rather than `std::optional`, reflecting GCC's C++ baseline.

## Dependencies
- Requires GCC `pretty-print.h` for `pretty_printer` and `ATTRIBUTE_GCC_PPDIAG`.
- Forward-declares `xml::node` because `dot::id` can hold HTML labels constructed from XML trees.
- Uses standard C++ library facilities: `std::string`, `std::vector`, `std::unique_ptr`.

## Integration Points
- Consumers construct `dot::graph` trees in memory, then call `print` or `make_svg_from_graph`.
- HTML labels can be produced either by passing an `xml::node` into `dot::id` or by using `graphviz_out` to stream tag structure directly.
- `edge_stmt` currently supports only node-to-node chains, not the full DOT grammar involving subgraphs on either side, which is a deliberate subset boundary that callers must respect.

## Risks
- The AST covers a practical subset of DOT, not the entire language; comments in the header explicitly document unsupported cases such as subgraph-based `edge_stmt` variants.
- Optional fields are represented by owning pointers, so copy/assignment behavior requires careful deep-copy logic, which the header partially implements for `port` and `node_id`.
- Because the public API exposes fields directly rather than through stricter builders, callers can construct malformed combinations unless they follow the intended grammar.

## Test/Build Signals
- No tests live in the header, but its design directly supports the `graphviz.cc` selftests that instantiate these classes and assert emitted DOT text.
- Rich comments map structs back to DOT grammar productions, which is a strong maintenance aid and an implicit specification.
