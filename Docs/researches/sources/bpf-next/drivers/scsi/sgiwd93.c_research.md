# Research: sources/bpf-next/drivers/scsi/sgiwd93.c

Source group: `group-003278-4690b217f117`
Grouped report: `Docs/researches/groups/group-003278-4690b217f117_research.md`

## `sources/bpf-next/drivers/scsi/sgiwd93.c`
Purpose: SGI IP22 platform driver that binds the generic `wd33c93` SCSI core to SGI HPC3 DMA hardware and platform wiring.

Important symbols/configuration: `struct ip22_hostdata` extends `WD33C93_hostdata` with DMA descriptor memory and device pointer; `fill_hpc_entries`, `dma_setup`, `dma_stop`, and `init_hpc_chain` program the HPC descriptor ring; `sgiwd93_probe` allocates the host, DMA descriptor page, initializes the WD33C93 core, requests IRQ, and scans the bus. `sgiwd93_template` sets host parameters such as queueing, scatter-gather, and `cmd_size = sizeof(struct scsi_pointer)`.

Dependencies/integration: depends on SGI-specific hardware headers (`hpc3.h`, `ip22.h`, `wd.h`), platform data (`struct sgiwd93_platform_data`), the WD33C93 core driver, and the SCSI host framework. Interrupt flow is thin: `sgiwd93_intr()` just locks and forwards to `wd33c93_intr()`.

Risks: DMA setup assumes the current transfer segment is represented by `scsi_pointer->ptr`/`this_residual`; descriptor construction is hardware-specific and capped at 8192-byte chunks. Resource handling is manual rather than devm-based, so probe/remove symmetry matters. The in-file comment flags an ABI issue around reset/abort handlers on 64-bit systems.

Study notes: read this as a glue layer, not a standalone SCSI implementation. The core control flow is `wd33c93_queuecommand` in the shared core, with this file only providing transport-specific DMA and IRQ hooks.
