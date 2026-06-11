# Research: sources/bpf-next/arch/arm/boot/compressed/head-sharpsl.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/head-sharpsl.S`
- Purpose: Sharp Zaurus-specific machine autodetection because the bootloader does not pass a machine ID.
- Important symbols/config: `__SharpSL_start`, board ID constants, `get_flash_ids`, and direct probing of TC6393, PXA CPU ID, W100, SCOOP2, and NAND flash ID.
- Dependencies/integration: included when `CONFIG_PXA_SHARPSL_DETECT_MACH_ID` is enabled; it sets `r7` to a `MACH_TYPE_*` value before normal boot continues.
- Risks/study notes: this is hardware-probe boot logic using fixed MMIO addresses, so it is brittle by design and very board-family specific.
