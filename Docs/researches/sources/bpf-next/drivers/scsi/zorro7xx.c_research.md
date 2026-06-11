# Research: sources/bpf-next/drivers/scsi/zorro7xx.c

Source group: `group-003284-ee5fe7a4b241`
Grouped report: `Docs/researches/groups/group-003284-ee5fe7a4b241_research.md`

## `sources/bpf-next/drivers/scsi/zorro7xx.c`
- Purpose: Amiga Zorro bus probe/remove wrapper for NCR53C710-based controllers, delegating controller behavior to the `53c700` core.
- Key symbols/config: `zorro7xx_driver_data[]` provides board-specific offsets; `zorro7xx_init_one()` reserves the Zorro device, maps registers, fills `NCR_700_Host_Parameters`, calls `NCR_700_detect()`, then requests the shared IRQ.
- Dependencies/integration: uses Zorro bus APIs, Amiga interrupt line `IRQ_AMIGA_PORTS`, and the `53c700` library for SCSI host implementation.
- Risks: `zorro7xx_scsi_driver_template.name` is mutated globally per device type; shared Zorro IDs/offset assumptions are board-specific and lightly validated; mapping/unmapping paths depend on address-space heuristics (`> 0x01000000`).
- Study notes: the file’s real value is the board table and address mapping logic; the NCR core does the heavy lifting after `NCR_700_detect()` succeeds.
