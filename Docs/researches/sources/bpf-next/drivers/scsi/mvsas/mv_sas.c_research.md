# Research: sources/bpf-next/drivers/scsi/mvsas/mv_sas.c

Source group: `group-003246-f7d2ddc58b43`
Grouped report: `Docs/researches/groups/group-003246-f7d2ddc58b43_research.md`

## `sources/bpf-next/drivers/scsi/mvsas/mv_sas.c`
- Purpose: core runtime for the Marvell `mvsas` libsas low-level driver. It manages SAS/SATA/SSP/SMP task preparation, ring submission/completion, phy/link events, device lifecycle, and error-handling/TMF paths.
- Important symbols:
  - Tag and slot management: `mvs_find_tag`, `mvs_tag_alloc/free`, `mvs_slot_task_free`, `mvs_slot_complete`.
  - Per-protocol command builders: `mvs_task_prep_smp`, `mvs_task_prep_ata`, `mvs_task_prep_ssp`, dispatched from `mvs_task_prep`.
  - Queue path: `mvs_queue_command` acquires `mvi->lock`, prepares DMA/headers, appends TX entry, and calls `MVS_CHIP_DISP->start_delivery`.
  - Completion/interrupt path: `mvs_int_rx`, `mvs_slot_complete`, `mvs_int_port`, `mvs_work_queue`.
  - Discovery/hotplug: `mvs_bytes_dmaed`, `mvs_update_phyinfo`, `mvs_port_notify_formed/deformed`, `mvs_dev_found/gone`.
  - Error recovery: `mvs_abort_task`, `mvs_lu_reset`, `mvs_I_T_nexus_reset`, `mvs_release_task`.
- Dependencies:
  - Strongly tied to libsas objects (`sas_task`, `domain_device`, `asd_sas_phy/port`, TMF helpers, notify callbacks).
  - Hardware-specific behavior is abstracted through `MVS_CHIP_DISP` function pointers from `struct mvs_dispatch`.
  - DMA APIs (`dma_map_sg`, `dma_pool_zalloc`, coherent slot buffers), scatterlists, and kernel work/timer infrastructure.
- Integration role: this is the policy/mechanics layer between libsas and chip backends. It builds controller-visible command tables/open frames/PRDs, tracks active requests per port/device, and translates hardware completion/error state back into libsas task status and callbacks.
- Risks:
  - Heavy lock/state coupling: `mvs_slot_complete` temporarily drops `mvi->lock` around `task_done`, so slot/device state must already be fully sanitized.
  - Buffer layout is manual and protocol-specific; mistakes in `MVS_*_CMD_SZ`, PRD sizing, or response-size math would corrupt DMA regions.
  - SATA/STP handling mixes device register-set allocation with running-request counts; leaks or double-frees would strand taskfile sets.
  - Multiple paths treat missing device/port as normal teardown; races with hot-unplug, PHY events, and abort/reset are a primary study area.
  - Some writes use raw casts into byte buffers (`*(u16 *)(buf_oaf + 2)`), so endianness/alignment assumptions matter.
- Study notes:
  - Follow `mvs_task_prep` -> protocol-specific prep -> TX ring write -> `mvs_int_rx` -> `mvs_slot_complete`.
  - Compare SAS vs SATA phy-attach flow in `mvs_update_phyinfo` and `mvs_int_port`; SATA waits for signature FIS, SAS fills identify data.
  - `mvs_do_release_task` is the cleanup bridge used by unplug/deformation/reset paths; it forces completion with `flags=1`.
