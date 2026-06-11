# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_meta.c

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_meta.c`
- Purpose: META-specific firmware backend handling boot wrapper configuration, LDR image parsing, segment MMU/cache configuration, and FW address encoding.
- Important symbols/configuration: `ROGUE_FW_HEAP_META_SHIFT`, `pvr_meta_cr_read32()`, `process_ldr_command_stream()`, `meta_ldr_cmd_*()`, `configure_seg_mmu()`, `configure_meta_caches()`, `pvr_meta_fw_process()`, and `pvr_fw_defs_meta`.
- Dependencies: depends on META loader/layout structs (`pvr_rogue_meta.h`), CR register macros, generic FW helpers, GEM/FW address helpers, and kernel VM mapping.
- Integration role: plugs into `pvr_fw_defs`; it transforms a META `.ldr` command stream into populated FW code/data/coremem buffers and emits bootloader configuration words into the code image.
- Risks: parsing is boundary-sensitive and easy to get wrong; the shown `switch` syntax around command decode appears malformed in the excerpt and is worth checking in-tree; coremem/global alias handling is architecture-specific and easy to regress.
- Study notes: the main conceptual split is “copy/zero sections from LDR blocks” versus “construct boot args for wrapper/MMU/caches.” `pvr_meta_get_fw_addr_with_offset()` also shows META’s address-based cacheability model.
