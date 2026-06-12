# Research: sources/gcc/contrib/header-tools/graph-include-web

## Purpose
This script builds a Graphviz visualization of direct include relationships for a selected set of source and header files.

## Important APIs/data structures
It uses `include_files`, `edges`, `one_c`, `clink`, and `noterm` as global state. `build_inclist` extracts direct include edges using `headerutils.build_include_list`, and `build_dot_file` writes the graph. `pretty_name` converts file names into Graphviz node ids.

## Control flow
After parsing options (`-f` list file, `-o` output stem, `-a` aggregate all `.c` files, `-at` aggregate but suppress terminal header-to-C edges, `-n` edge threshold), the script walks the requested file set. Source files generate edges from included headers to the source node; headers are then recursively expanded one level at a time from the `include_files` list. Terminal headers are rendered with filled style. Finally, it chooses `sfdp` for dense graphs or `dot` otherwise.

## Dependencies
Depends on `headerutils.py` plus Graphviz tools `dot` and `sfdp`.

## Integration points
Useful for manual analysis of header layering or for presenting include structure before running reordering and reduction tools.

## Risks
It models only direct textual includes, not macro-provided dependencies or conditional logic. The recursion is breadth-by-collection rather than cycle-aware graph traversal, so very large file sets can generate dense, noisy graphs.

## Test/build signals
Success creates a `.dot` file and a rendered `.png`. Edge count determines which renderer is invoked.
