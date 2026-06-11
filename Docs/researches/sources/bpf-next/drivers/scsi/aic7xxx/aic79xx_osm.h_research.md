# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_osm.h

Source group: `group-003173-402fd471a114`
Grouped report: `Docs/researches/groups/group-003173-402fd471a114_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_osm.h`
- Purpose: Linux-specific public header for the AIC79xx OSM layer, defining bus-space/DMA shims, platform data, per-device queue state, locking helpers, transaction-status wrappers, and Linux-facing prototypes.
- Important symbols: `bus_space_tag_t`/`bus_space_handle_t`; `struct ahd_linux_dma_tag`; `struct ahd_linux_device` with `active`, `openings`, `maxtags`, queue-full adaptation counters, and periodic ordered-tag tracking; `struct ahd_platform_data` with `spin_lock`, `eh_done`, `host`, IRQ, and target table.
- Configuration/macros: `AIC79XX_DRIVER_VERSION`, `AHD_NSEG`, debug gating via `CONFIG_AIC79XX_DEBUG_*`, `bootverbose` alias, DMA sync flag constants, PCI register constants, and inlined lock/status helpers.
- Dependencies: pulls in Linux kernel headers, Linux SCSI SPI transport headers, and shared core headers `cam.h`, `queue.h`, `scsi_message.h`, `scsi_iu.h`, `aiclib.h`, then `aic79xx.h`.
- Integration role: establishes the ABI between the shared core and Linux OSM code: the core stores Linux-owned objects in `platform_data` and `scb_platform_data`, while Linux completion code uses the inline wrappers to read/write CAM-style status into `struct scsi_cmnd`.
- Risks: many wrappers assume `scb->io_ctx` is valid; several helpers encode Linux policy rather than hardware facts, for example autosense always enabled and `ahd_platform_abort_scbs()` exposed even though the visible implementation is a stub.
- Study notes: use this header as the map for OSM/core ownership boundaries. `struct ahd_linux_device` is especially important for understanding queue management in `aic79xx_osm.c`.
