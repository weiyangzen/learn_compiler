# Research: sources/dtc/livetree.c

## Purpose
`livetree.c` defines and manipulates DTC's in-memory device-tree model. It covers node/property construction, merging, deletion marking, traversal helpers, sorting, phandle allocation, and generation/consumption of overlay metadata trees such as `__symbols__`, `__fixups__`, and `__local_fixups__`.

## Important APIs/Data Structures
- Constructors and mutators: `build_property()`, `build_node()`, `add_property()`, `add_child()`, `merge_nodes()`, `delete_node()`, `delete_property()`.
- Lookup helpers: `get_property()`, `get_node_by_path()`, `get_node_by_label()`, `get_node_by_ref()`, `get_node_by_phandle()`.
- Phandle and ordering helpers: `get_node_phandle()`, `guess_boot_cpuid()`, `sort_tree()`.
- Overlay metadata generation: `generate_label_tree()`, `generate_fixups_tree()`, `generate_local_fixups_tree()`, `fixup_phandles()`, `local_fixup_phandles()`.

## Control Flow
The file is organized in layers. Early functions build and mutate the live tree structure. Mid-file helpers provide lookup and sorting utilities over that structure. Late-file routines analyze markers and references to synthesize or consume overlay support trees. The overlay-related logic recursively traverses the entire tree, finding unresolved external phandle references for `__fixups__`, resolved local references for `__local_fixups__`, and labels for `__symbols__`.

## Dependencies
It depends on DTC core headers and data-buffer/marker utilities defined elsewhere in the compiler. It also uses FDT byte-order helpers where property payloads represent cells.

## Integration Points
This is the central in-memory representation consumed by `flattree.c` during blob emission and rebuilt by `flattree.c` during blob parsing. It also underpins overlay metadata generation that later drives `libfdt` overlay application.

## Risks
A number of operations are recursive and global, so very large trees can stress stack depth and performance. `get_node_phandle()` uses a static local counter, which is simple but makes phandle allocation stateful across calls. The overlay metadata routines tolerate some malformed preexisting trees only by warning, so stale metadata can silently reduce output quality.

## Test/Build Signals
`livetree.c` is compiled into the main `dtc` executable. Because it owns core compiler data structures, broad compiler tests and overlay-generation tests are the relevant validation signals.
