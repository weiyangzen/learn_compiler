# Research: sources/bpf-next/arch/mips/include/asm/dmi.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dmi.h`
- Purpose: MIPS DMI/SMBIOS mapping/allocation hooks.
- Important symbols/config: early/remap helpers mapped to `ioremap/ioremap_cache`, `dmi_alloc` via `memblock_alloc_low`, optional `SMBIOS_ENTRY_POINT_SCAN_START` for Loongson64.
- Dependencies/integration/risk: used by generic DMI code before SLAB exists. Risk is platform-specific entry-point scan only defined for some machines.
