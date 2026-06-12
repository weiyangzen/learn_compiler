# Research: sources/cargo/src/cargo/ops/tree/format/mod.rs

## Purpose
This file implements the format-pattern compiler and renderer for `cargo tree --format`. It maps parsed placeholders into displayable package or feature-node text.

## Important APIs/Data Structures
- `Pattern(Vec<Chunk>)`: compiled format representation.
- `Pattern::new(format)`: parses user format strings into typed chunks.
- `Pattern::display(graph, node_index)`: creates a display adapter.
- `Display<'a>`: `fmt::Display` implementation used during tree printing.
- `Chunk`: local enum for raw text and supported placeholders such as package, license, repository, features, and lib name.

## Control Flow
- `Pattern::new` iterates over `parse::Parser`, converting raw parser tokens into typed `Chunk` values.
- Unsupported placeholders and parser errors are converted into immediate `anyhow` failures.
- `Display::fmt` switches on the graph node type.
- For `Node::Package`, it renders each chunk by querying package metadata, version, source ID, feature list, or first library target.
- For `Node::Feature`, it renders a synthetic string of the form `crate feature "name"` and appends `(command-line)` when the graph marks it as CLI-originated.

## Dependencies
- Depends on the sibling parser module for tokenization.
- Uses the tree graph model (`Graph`, `Node`, `NodeId`) for data access.
- Uses package metadata and target information through the graph’s package lookup.

## Integration Points
- Consumed by `tree::mod::print`, where the compiled `Pattern` drives every line of tree output.
- The placeholder set constrains what `cargo tree --format` can express without modifying the graph layer.

## Risks
- Any new placeholder requires coordinated changes in both parser acceptance and `Display::fmt`.
- Package and feature nodes render very differently; custom formats that assume package-only data will naturally produce sparse output for feature nodes.

## Test/Build Signals
- Parsing failures for unsupported placeholders and malformed braces are explicit runtime signals.
- Formatting behavior is snapshot-friendly because it deterministically maps graph nodes to strings.
