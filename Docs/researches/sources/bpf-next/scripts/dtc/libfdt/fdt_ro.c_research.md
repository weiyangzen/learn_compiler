# Research: sources/bpf-next/scripts/dtc/libfdt/fdt_ro.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/libfdt/fdt_ro.c`
- Purpose: read-only libfdt query layer for strings, paths, properties, phandles, aliases, traversal, stringlists, and compatibility matching.
- Important symbols/config: central walkers include `fdt_next_node()`, `fdt_first_subnode()`, `fdt_next_subnode()`, property offset APIs, and path resolution helpers; handles old-version quirks such as pre-v16 property realignment and fullpath node names.
- Dependencies/integration: builds on `fdt.c` primitives like `fdt_next_tag()` and `fdt_offset_ptr`; exposed APIs are the main consumer interface for read-only DTB inspection.
- Risks: many functions mix validation and fast paths via `can_assume(...)`; several searches are linear scans over the whole tree or property lists, favoring simplicity over performance.
- Study notes: aliases come from `/aliases`, symbols from `/__symbols__`, and phandle lookup accepts either `phandle` or `linux,phandle`.
