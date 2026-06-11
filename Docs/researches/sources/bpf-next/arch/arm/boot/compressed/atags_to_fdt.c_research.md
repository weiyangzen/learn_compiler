# Research: sources/bpf-next/arch/arm/boot/compressed/atags_to_fdt.c

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/atags_to_fdt.c`
- Purpose: translates legacy ARM ATAG boot data into a mutable FDT in the decompressor.
- Important symbols/config: `atags_to_fdt()`, helper setters/getters (`setprop*`, `getprop`, `get_cell_size`), `merge_fdt_bootargs()`, `hex_str()`, and `NR_BANKS`.
- Dependencies/integration: uses `libfdt`, `asm/setup.h`, and `misc.h`; called from `head.S` when `CONFIG_ARM_APPENDED_DTB` and optionally `CONFIG_ARM_ATAG_DTB_COMPAT` are enabled.
- Risks/study notes: only a subset of ATAGs is handled (`CMDLINE`, `MEM`, `INITRD2`, `SERIAL`); memory bank accumulation is bounded by `NR_BANKS`; bootarg merge behavior differs based on `CONFIG_ARM_ATAG_DTB_COMPAT_CMDLINE_EXTEND`.
