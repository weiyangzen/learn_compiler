# Research: sources/bpf-next/scripts/dtc/libfdt/fdt_wip.c

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/dtc/libfdt/fdt_wip.c`
- Purpose: provides write-in-place DTB mutation helpers that do not resize or repack the blob.
- Important symbols/configuration: `fdt_setprop_inplace_namelen_partial()` updates a byte range inside an existing property; `fdt_setprop_inplace()` requires exact existing length match; `fdt_nop_region_()` overwrites words with `FDT_NOP`; `fdt_nop_property()` and `fdt_nop_node()` logically remove content without shifting later offsets.
- Dependencies: uses public property lookup routines from libfdt (`fdt_getprop*()`, `fdt_get_property_w()`, `fdt_next_node()`) and endian helpers for `FDT_NOP`.
- Integration role: supports callers that need safe in-place edits for fixed-size values or tombstoning content while preserving surrounding layout and offsets.
- Risks and study notes: partial update bounds check is `proplen < len + idx`; NOPing preserves dead space rather than reclaiming it, so follow-on tools must tolerate holes; subtree removal depends on `fdt_node_end_offset_()` walking structure tags correctly.
