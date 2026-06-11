# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_osm.h

Source group: `group-003175-02b13478de3e`
Grouped report: `Docs/researches/groups/group-003175-02b13478de3e_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic7xxx_osm.h`
- Purpose: Linux-facing portability layer header defining DMA abstractions, platform data, locking, transaction wrappers, and Linux declarations required by the generic aic7xxx core.
- Important symbols/config: `bus_dma_*` typedefs/wrappers, `AHC_NSEG`, `AIC7XXX_DRIVER_VERSION`, `struct ahc_linux_device`, `struct scb_platform_data`, `struct ahc_platform_data`, debug gating via `CONFIG_AIC7XXX_DEBUG_ENABLE` and `CONFIG_AIC7XXX_REG_PRETTY_PRINT`.
- Dependencies/integration: includes Linux PCI/SCSI/transport headers plus local `cam.h`, `queue.h`, `scsi_message.h`, `aiclib.h`, then `aic7xxx.h`; exports PCI/EISA init hooks and transaction status helpers used throughout `aic7xxx_osm.c` and PCI code.
- Risks/study notes: DMA abstraction is intentionally thin and Linux-specific; `ahc_dmamap_sync` is a no-op macro with a comment questioning correctness on some architectures; several inline hooks are empty (`ahc_scb_timer_reset`, `ahc_platform_scb_free`, notification hook), so behavior must be validated in core paths rather than assumed from BSD-origin interfaces.
