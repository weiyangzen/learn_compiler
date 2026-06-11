# Research: sources/bpf-next/scripts/dtc/livetree.c

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/dtc/livetree.c`
- Purpose: builds and mutates dtc’s in-memory parse tree (`struct node`, `struct property`, `struct reserve_info`, `struct dt_info`) before serialization or further transformations.
- Important symbols/configuration: constructors like `build_property()`, `build_node()`, `build_dt_info()`; merge logic in `merge_nodes()` for overlays/overrides; reference resolution helpers `get_node_by_path()`, `get_node_by_label()`, `get_node_by_ref()`; phandle assignment via `get_node_phandle()`; generated metadata trees `generate_label_tree()`, `generate_fixups_tree()`, `generate_local_fixups_tree()`.
- Dependencies: depends on `dtc.h` types/macros and `srcpos` ownership helpers; uses libfdt endian helpers for phandle/property cells.
- Integration role: core semantic model between parsing and emission. It handles delete markers, label propagation, overlay orphan fragments, phandle generation, and tree sorting before output.
- Risks and study notes: many operations mark nodes/properties deleted instead of freeing recursively, so traversals must choose `for_each_*` vs `for_each_*_withdel` carefully; `get_node_phandle()` uses a static local counter, which is simple but stateful; merge semantics replace colliding properties wholesale except labels/source positions.
