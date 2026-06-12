# Research: sources/gcc/gcc/graphviz.cc

## Purpose
This file implements GCC's lightweight Graphviz DOT emission library and optional DOT-to-SVG conversion helper. It provides concrete printing logic for the DOT AST declared in `graphviz.h`, stream-oriented helpers for HTML-like labels, and a small selftest suite that verifies textual output.

## Important APIs/Data Structures
- Formatting helpers:
  - `dot::writer::write_indent`
  - `graphviz_out::print`, `println`
  - `graphviz_out::{begin_tr,end_tr,begin_td,end_td,begin_trtd,end_tdtr}`
- DOT AST printer implementations:
  - `dot::id::print`, `is_identifier_p`
  - `kv_pair::print`
  - `attr_list::print`
  - `stmt_list::print`, `add_edge`, `add_attr`
  - `graph::print`
  - `node_stmt::print`, `attr_stmt::print`, `kv_stmt::print`
  - `node_id::print`, `port::print`, `edge_stmt::print`, `subgraph::print`
- Graphviz subprocess bridge:
  - `make_svg_document_buffer_from_graph`
  - `make_svg_from_graph`
- Selftests under `CHECKING_P`:
  - `test_ids`
  - `test_trivial_graph`
  - `test_layout_example`
  - `graphviz_cc_tests`

## Control Flow
The basic path is AST-to-text printing. Each AST node's `print` method emits DOT syntax through `dot::writer`, which manages indentation and delegates actual character output to GCC's `pretty_printer`. `graphviz_out` extends this with convenience methods aimed at writing Graphviz HTML-like table labels while ensuring text is flushed directly to the stream for escaping behavior.

When SVG output is requested, `make_svg_document_buffer_from_graph` serializes a `dot::graph` into the stdin of a `dot -Tsvg` subprocess using GCC's `pex` abstraction, then reads stdout back into a string. `make_svg_from_graph` strips the XML header and returns the Graphviz-produced SVG subtree as an `xml::raw` node.

The selftests exercise three increasingly rich cases: identifier lexing, a trivial graph with labels and colors, and a complex HTML-table layout example mirrored from Graphviz documentation. The tests assert exact emitted DOT text, not rendered geometry.

## Dependencies
- GCC `pretty_printer` infrastructure.
- `xml.h` and `xml-printer.h` for HTML-label construction and SVG wrapping.
- `pex.h` for subprocess execution of the external `dot` binary.
- `selftest.h` for in-process assertions.
- Standard library containers and strings enabled by `INCLUDE_MAP`, `INCLUDE_STRING`, and `INCLUDE_VECTOR`.

## Integration Points
- Serves any GCC subsystem that wants structured DOT output without manual string concatenation.
- `make_svg_from_graph` is the bridge from internal DOT ASTs to embeddable SVG/XML content, assuming Graphviz is available at runtime.
- `graphviz_out` is specifically suited for components that need HTML-like record/table labels and must interleave escaped text with literal tag emission.

## Risks
- SVG generation trusts the output of an external `dot` subprocess and parses it only by string slicing around a known comment marker; this is pragmatic but brittle.
- Runtime availability of the `dot` executable is required for SVG conversion, but not for plain DOT printing.
- Exact selftest string expectations make formatting changes highly visible, which is good for stability but can make harmless whitespace edits noisy.

## Test/Build Signals
- Contains explicit selftests guarded by `CHECKING_P`, giving this file stronger local coverage than most of the Graphite files.
- The tests validate serialization behavior only; subprocess invocation success and SVG validity are not deeply unit-tested here.
