# Research: sources/bpf-next/drivers/scsi/pm8001/pm8001_init.c

Source group: `group-003251-955e92ccd80a`
Grouped report: `Docs/researches/groups/group-003251-955e92ccd80a_research.md`

## `sources/bpf-next/drivers/scsi/pm8001/pm8001_init.c`

Purpose: module/bootstrap layer for the `pm80xx` PCI SAS/SATA LLDD. It binds supported PMC/Adaptec/ATTO controllers, allocates host/HBA state, maps BARs and DMA regions, sets up interrupts/tasklets, initializes firmware-facing queues/memory, reads SAS addresses and PHY settings, registers with SCSI/libsas, and tears everything down on remove/suspend/resume.

Important symbols/configuration:
- Module params: `logging_level`, `link_rate`, `use_msix`, `use_tasklet`, `read_wwn`, `pcs_event_log_severity`. These directly affect runtime behavior and bring-up paths.
- `pm8001_chips[]` maps chip IDs to capabilities (`encrypt`, `n_phy`) and dispatch tables (`pm8001_8001_dispatch` vs `pm8001_80xx_dispatch`).
- `pm8001_sht` is the SCSI host template; `pm8001_transport_ops` is the libsas LLDD vtable.
- `pm8001_alloc()` sizes/allocates controller DMA regions: event logs, queue indices, inbound/outbound queues, NVMD, flash, forensic buffer, then allocates `devices[]`.
- `pm8001_init_ccb_tag()` derives queue depth from firmware `main_cfg_tbl.pm80xx_tbl.max_out_io`, reserves low tags, and allocates per-CCB PRD DMA buffers.
- Interrupt setup is split across `pm8001_setup_msix()`, `pm8001_request_msix()`, `pm8001_request_irq()`, `pm8001_free_irq()`, with optional tasklet deferral.
- PHY/SAS identity setup is split across `pm8001_init_sas_add()`, `pm8001_get_phy_settings_info()`, and ATTO-specific `pm8001_set_phy_settings_ven_117c_12G()`.

Dependencies:
- Heavy kernel integration: PCI core, DMA API, workqueues, MSI-X/INTx IRQ APIs, tasklets, SCSI host layer, libsas transport registration, blk-mq queue mapping.
- Hardware-specific behavior is abstracted behind `PM8001_CHIP_DISP` dispatch methods such as `chip_init`, `isr`, `get_nvmd_req`, `phy_start_req`, `interrupt_enable`.
- Uses types and constants from `pm8001_sas.h`, `pm8001_chips.h`, `pm80xx_hwi.h`.

Integration role:
- Central lifecycle owner for the driver. `pm8001_pci_probe()` sequences PCI enablement -> host allocation -> chip init -> CCB/tag setup -> SCSI/libsas registration -> PHY/address configuration -> scan start.
- Resume path largely replays bring-up: DMA mask, chip init, IRQ re-request, PHY restart.
- Exports the PCI ID table and module entry/exit points for kernel device-driver binding.

Risks:
- Error unwinding is intricate and asymmetric. `pm8001_alloc()` returns `1` on failure instead of errno, and mixed cleanup paths make leaks/double-frees easy to miss.
- `pm8001_request_msix()` free-on-error loop appears to use `i` instead of `j` in `free_irq(...)`, which looks like a bug in partial rollback.
- `pm8001_init_ccb_tag()` does not visibly free already-allocated PRD buffers on mid-loop failure.
- SAS address extraction relies on device/vendor-specific raw offsets into `payload.func_specific`; correctness depends on firmware/VPD layouts not described here.
- Tasklet/module-param descriptions use `MODULE_PARM_DESC(zoned, ...)`, which looks copy-pasted and misleading rather than functionally relevant.
- Resume failure path calls `scsi_remove_host()` but does not show full recovery/rollback of IRQ/tasklet/chip state.

Study notes:
- Read this together with the dispatch implementations to understand what each `chip_*` and request method actually programs.
- The queue/memory layout logic in `pm8001_alloc()` is the best entry point for firmware ABI expectations.
- ATTO-specific PHY tuning and WWN extraction are vendor forks embedded directly in init flow.
