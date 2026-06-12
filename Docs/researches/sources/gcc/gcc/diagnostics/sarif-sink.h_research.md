# Research: sources/gcc/gcc/diagnostics/sarif-sink.h

## Purpose
`sarif-sink.h` declares the SARIF-facing public API for the diagnostics subsystem: how SARIF outputs are opened, how SARIF sinks are installed, which serialization and generation options exist, and which helper object types are exposed for property-bag and graph construction.

## Important APIs/Data Structures
- Sink setup functions: `open_sarif_output_file`, `init_sarif_stderr`, `init_sarif_file`, `init_sarif_stream`, `make_sarif_sink`, and `maybe_open_sarif_sink_for_socket`.
- `sarif_serialization_kind`: currently only `json`, separating file naming/transport policy from the generated SARIF content.
- `sarif_serialization_format` plus `sarif_serialization_format_json`: abstract and concrete serializers for writing a SARIF JSON tree.
- `sarif_version` and `sarif_generation_options`: generation policy knobs, including SARIF version selection and optional state-graph emission.
- `sarif_property_bag`, `sarif_object`, `sarif_graph`, `sarif_node`, `sarif_edge`: thin JSON-derived wrappers with helpers for logical-location and graph embedding.
- Graph conversion helpers: `make_sarif_graph`, `make_sarif_node`, `make_sarif_edge`.

## Control Flow
- The header defines the factory and initialization entry points; actual flow lives in `sarif-sink.cc`.
- Consumers choose a serializer and generation options, then either initialize a context sink directly or build a `sink` instance through `make_sarif_sink`.
- Property-bag helpers allow later stages to attach logical-location and graph metadata without directly manipulating raw JSON objects.

## Dependencies
- Includes `json.h`, `diagnostics/sink.h`, `diagnostics/output-file.h`, and `diagnostics/logical-locations.h`.
- Forward declares digraph types and core SARIF builder/location-manager types to keep the public interface smaller.

## Integration Points
- Extends the generic sink contract declared in `sink.h`.
- Works with output-file handling for `.sarif` emission.
- Logical-location support and graph helpers connect SARIF output to the path, graph, and metadata features used across the diagnostics subsystem.

## Risks
- Public APIs expose multiple initialization paths; callers must choose a setup flow that matches ownership of `context`, `line_maps`, and output streams.
- The header only advertises one serialization kind today, but the abstractions imply future extensions that would need consistent file suffix and writer behavior.
- Because many types are forward declared, misuse may compile until link time if implementations are not available.

## Test/Build Signals
- The explicit `dump` support on serialization/generation objects suggests checked-build introspection is part of the maintenance story.
- Socket support is marked as optional/experimental by the corresponding implementation entry point.
