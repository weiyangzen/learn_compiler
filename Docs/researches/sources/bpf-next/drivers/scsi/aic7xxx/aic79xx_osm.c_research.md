# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_osm.c

Source group: `group-003173-402fd471a114`
Grouped report: `Docs/researches/groups/group-003173-402fd471a114_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_osm.c`
- Purpose: main Linux OSM layer for AIC79xx: module params, SCSI host registration, command submission/completion, error recovery, DMA shims, transport negotiation hooks, and module init/exit.
- Important symbols/configuration: module params such as `aic79xx_no_reset`, `aic79xx_extended`, `aic79xx_pci_parity`, `aic79xx_allow_memio`, `aic79xx_seltime`, `aic79xx_periodic_otag`, `aic79xx_slowcrc`; per-target queue-depth tables `aic79xx_tag_info`; IOCELL tuning in `aic79xx_iocell_info`; `aic79xx_driver_template`; boot-param parser `aic79xx_setup()`.
- Command path: `ahd_linux_queue_lck()` calls `ahd_linux_run_command()`, which maps Linux scatterlists with `scsi_dma_map()`, allocates an SCB via `ahd_get_scb()`, fills `hardware_scb`, builds SGs with `ahd_sg_setup()`, updates per-device queue accounting, and queues through `ahd_queue_scb()`.
- Completion/error path: `ahd_done()` removes the SCB from `pending_scbs`, updates queue depth counters, unmaps DMA, translates transport/sense outcomes, and finishes via `ahd_linux_queue_cmd_complete()`; recovery paths are `ahd_linux_abort()`, `ahd_linux_dev_reset()`, and `ahd_linux_bus_reset()`.
- Dependencies: deep coupling to Linux SCSI midlayer (`Scsi_Host`, `scsi_target`, SPI transport helpers), Linux DMA/PCI APIs, and core adapter functions such as `ahd_reset_channel`, `ahd_fetch_transinfo`, `ahd_set_syncrate`, `ahd_search_qinfifo`, `ahd_pause_and_flushwork`.
- Integration role: this is the dominant glue layer translating between Linux SCSI semantics and the shared Adaptec core; `ahd_linux_init()` also attaches the SPI transport template and delegates PCI discovery to `ahd_linux_pci_init()`.
- Risks: recovery code is stateful and timing-sensitive (`wait_for_completion_timeout`, pause/unpause, QINFIFO surgery); queue-depth adaptation can underflow/overconstrain `openings` if device/core state diverges; DMA tag/map helpers are intentionally minimal and assume init-time usage for some paths.
- Study notes: follow three threads in order: `ahd_linux_register_host()`, `ahd_linux_run_command()`, and `ahd_done()`. Then read `aic79xx_setup()` and the SPI `.set_*` handlers to understand runtime tuning.
