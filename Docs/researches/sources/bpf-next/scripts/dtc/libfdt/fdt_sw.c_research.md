# Research: sources/bpf-next/scripts/dtc/libfdt/fdt_sw.c

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/dtc/libfdt/fdt_sw.c`
- Purpose: implements libfdt’s sequential-write builder for creating a DTB from scratch, with explicit phases for reserve map, structure block, and finalization.
- Important symbols/configuration: `fdt_sw_probe_*()` enforce creation-state transitions; `sw_flags()` reuses `last_comp_version` as temporary creation flags storage; `fdt_grab_space_()` grows the struct block with overflow/space checks; `FDT_CREATE_FLAG_NO_NAME_DEDUP` changes property-name string-table handling.
- Dependencies: relies on `libfdt.h` public ABI, `libfdt_internal.h` helpers like `fdt_offset_ptr_w_()` and `fdt_find_string_()`, and endian helpers from `libfdt_env.h`.
- Integration role: backs public APIs such as `fdt_create*()`, `fdt_begin_node()`, `fdt_property*()`, and `fdt_finish()`, producing a normal `FDT_MAGIC` blob at the end by relocating the temporary reverse-grown string table and fixing `nameoff` values.
- Risks and study notes: intermediate state is encoded in header fields, so partially built blobs are intentionally nonstandard; `fdt_add_string_()` returns negative offsets into the reverse-built string table, which `fdt_finish()` later converts; rollback for failed property allocation only removes the most recent string and assumes append-only string growth.
