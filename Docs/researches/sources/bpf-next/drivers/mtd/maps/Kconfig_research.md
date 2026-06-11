# Research: sources/bpf-next/drivers/mtd/maps/Kconfig

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/Kconfig`
- Top-level Kconfig menu for MTD mapping drivers. Important configuration hubs are `MTD_COMPLEX_MAPPINGS`, `MTD_PHYSMAP` plus its OF/compat/platform variants, and many board-specific map drivers (`AMD76XROM`, `ICHXROM`, `PXA2XX`, `PCMCIA`, `PLATRAM`, `LANTIQ`, etc.).
- Integration role is to select the address-mapping layer that sits beneath flash chip drivers (`cfi_probe`, `jedec_probe`, `map_rom`, `qinfo_probe`, etc.). Study note: `MTD_PHYSMAP` explicitly depends on `MTD_LPDDR`, so the generic physmap path can front LPDDR devices too.
