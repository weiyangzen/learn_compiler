# Research: sources/bpf-next/scripts/dtc/libfdt/fdt_rw.c

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/dtc/libfdt/fdt_rw.c`
- Purpose: writable libfdt mutation layer for properties, subnodes, reserve map entries, packing, and layout normalization.
- Important symbols/config: probe gate `fdt_rw_probe_()` enforces version/layout suitability; structural edits are implemented by splice helpers `fdt_splice_`, `fdt_splice_mem_rsv_`, `fdt_splice_struct_`, `fdt_splice_string_`; string table dedup uses `fdt_find_add_string_()`.
- Dependencies/integration: complements `fdt_ro.c`; many public mutators (`fdt_setprop_*`, `fdt_appendprop`, `fdt_add_subnode*`, `fdt_open_into`, `fdt_pack`) rely on careful offset updates across the three DTB blocks.
- Risks: in-place editing is offset-sensitive and space-limited; rollback is partial and controlled by `can_assume(NO_ROLLBACK)`; malformed layout returns `-FDT_ERR_BADLAYOUT` before mutation.
- Study notes: `fdt_open_into()` can reorder mispacked older blobs into a canonical v17-style writable layout before edits.
