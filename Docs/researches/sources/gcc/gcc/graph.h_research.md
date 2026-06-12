# Research: sources/gcc/gcc/graph.h

## Purpose
`graph.h` is the public header for GCC graph-dump routines. It exposes a minimal interface for printing CFG graphs and managing graph dump files.

## Important APIs/data structures
- `print_graph_cfg(const char *, struct function *)` dumps a function CFG into a DOT file based on a path base name.
- `clean_graph_dump_file(const char *)` initializes a graph dump file.
- `finish_graph_dump_file(const char *)` closes/finalizes the DOT graph structure.
- The header intentionally exports functions only; it defines no local structs or classes.

## Control flow
- Consumers include this header, call `clean_graph_dump_file` once, emit one or more CFG subgraphs via `print_graph_cfg`, and then call `finish_graph_dump_file`.
- The actual DOT formatting and file I/O live in `graph.cc`; this header is just the linkage surface.

## Dependencies
- Depends on `struct function` being declared by GCC core headers before or around inclusion.
- Bound directly to the implementation in `graph.cc`.

## Integration points
- Used by GCC passes or dump infrastructure that want CFG visualizations without depending on `graph.cc` internals.
- Serves as the narrow ABI boundary for graph-dump support inside GCC.

## Risks
- The interface is tiny, so risk is mostly in signature drift between header and implementation.
- Because the header hides all details, misuse is possible if callers do not respect the intended open/emit/finish ordering.

## Test/build signals
- Build success requires this header to stay synchronized with `graph.cc`.
- End-to-end graph dump generation is the only meaningful runtime validation signal.
