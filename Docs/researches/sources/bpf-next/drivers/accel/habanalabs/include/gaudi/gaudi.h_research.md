# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi.h`
- Purpose: small hand-written platform constants header for Gaudi memory map, BAR layout, engine counts, and basic device geometry.
- Important symbols/config: BAR IDs/sizes (`SRAM_BAR_ID`, `CFG_BAR_ID`, `HBM_BAR_ID`); physical/virtual base windows (`CFG_BASE`, `SRAM_BASE_ADDR`, `SPI_FLASH_BASE_ADDR`, scratchpad and firmware SRAM regions); host/DRAM physical ranges; `GAUDI_MSI_ENTRIES`; engine counts (`MME_NUMBER_OF_*`, `TPC_NUMBER_OF_ENGINES`, `DMA_NUMBER_OF_CHANNELS`, `NIC_NUMBER_OF_MACROS/ENGINES`, `NUMBER_OF_IF`); `QMAN_PQ_ENTRY_SIZE`, `DEVICE_CACHE_LINE_SIZE`, `MAX_ASID`.
- Dependencies: standalone constants; included broadly by Gaudi driver code.
- Integration role: central source for resource sizing, engine enumeration, and address-space assumptions used during init, MMU programming, queue sizing, and interrupt setup.
- Risks: these values are hardware-defining and not self-validating; mismatches propagate widely. `HOST_PHYS_SIZE` is unusually large and comments are essential to interpret it correctly.
- Study notes: counts line up with other headers in this subset, especially 8 TPCs and multi-engine NIC/QMAN/event tables.
