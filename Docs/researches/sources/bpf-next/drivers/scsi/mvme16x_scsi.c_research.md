# Research: sources/bpf-next/drivers/scsi/mvme16x_scsi.c

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mvme16x_scsi.c`
- Purpose: platform driver that instantiates an NCR53C710 SCSI host on MVME16x boards using the shared `53c700` core.
- Important symbols: `mvme16x_probe()` validates machine type and board config, fills `NCR_700_Host_Parameters`, calls `NCR_700_detect()`, requests the IRQ, enables PCCchip2 interrupt routing, and scans the bus; `mvme16x_device_remove()` undoes that state.
- Dependencies: platform bus, MVME16x board registers/constants, `53c700.h`, and SPI transport headers pulled in for the generic SCSI stack.
- Integration role: board-specific probe/remove wrapper around the generic NCR53C710 driver.
- Risks: probe returns `-ENODEV` through the common `out:` path even for allocation or setup failures, which loses failure specificity. Interrupt enablement is hard-coded through a raw big-endian register at `0xfff4202c`.
- Study notes: unlike the older MVME147 driver, this one is structured as a platform driver and delegates almost all controller behavior to the NCR_700 core.
