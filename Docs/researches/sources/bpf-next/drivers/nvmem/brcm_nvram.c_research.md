# Research: sources/bpf-next/drivers/nvmem/brcm_nvram.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/brcm_nvram.c`
Purpose: maps Broadcom firmware NVRAM blobs as an NVMEM device and auto-discovers variable cells.

Important symbols: `brcm_nvram_copy_data()` snapshots the mapped region, trims padding, and initializes legacy bcm47xx parsing; `brcm_nvram_parse()` validates magic/length; `brcm_nvram_add_cells()` walks `key=value` strings to create dynamic `nvmem_cell_info` entries, with MAC-address post-processing.

Dependencies/integration: MMIO platform driver, NVMEM provider/consumer APIs, OF child lookup for per-cell DT nodes, and Broadcom legacy helper `bcm47xx_nvram_init_from_iomem()`.

Risks/study notes: parser temporarily mutates the copied buffer to inject NUL terminators. Device size and NVRAM-reported length are validated, but malformed variable tables can still truncate discovery early. Reads beyond parsed data are padded with the trailing byte value.
