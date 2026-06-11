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

## `sources/bpf-next/drivers/scsi/pm8001/pm8001_sas.c`

Purpose: libsas-facing operational layer. It handles task submission, CCB/tag lifecycle, device discovery/removal notifications, PHY control, error handling, resets/aborts, and some debugging/trace support for in-flight commands.

Important symbols/configuration:
- Tag management: `pm8001_tag_alloc()`, `pm8001_tag_free()`, `pm8001_find_tag()`. Reserved tags come from a bitmap for non-block-layer-tagged operations.
- DMA helper: `pm8001_mem_alloc()` over-allocates coherent memory and returns aligned physical/virtual addresses for firmware-visible buffers.
- Task dispatch path: `pm8001_queue_command()` -> `pm8001_ccb_alloc()` -> `pm8001_deliver_command()` -> protocol-specific prep (`smp_req`, `ssp_io_req`, `ssp_tm_req`, `sata_req`, `task_abort`).
- Completion cleanup: `pm8001_ccb_task_free()` unmaps DMA and clears CCB/task association.
- Discovery/device state: `pm8001_dev_found_notify()` allocates a `pm8001_device`, records topology info (`attached_phy`), and sends `reg_dev_req`; `pm8001_dev_gone_notify()` aborts running work, deregisters, and frees device state.
- PHY control: `pm8001_phy_control()` handles link-rate changes, resets, disable, and event-counter reads; it contains chip-specific BAR4 shifting for `chip_8001`.
- EH paths: `pm8001_abort_task()`, `pm8001_lu_reset()`, `pm8001_I_T_nexus_reset()`, `pm8001_I_T_nexus_event_handler()`, `pm8001_query_task()`, `pm8001_open_reject_retry()`.

Dependencies:
- Directly depends on libsas object model: `sas_task`, `domain_device`, `asd_sas_phy`, `sas_phy_reset`, `sas_execute_internal_abort_*`, `sas_register_ha`-driven callbacks.
- Uses ATA/libata fields for STP/SATA tasks via `ata_queued_cmd`.
- Hardware actions are entirely delegated through `PM8001_CHIP_DISP`.

Integration role:
- This is the driver’s runtime command/data plane between libsas and firmware.
- It translates SAS/SATA/SMP/TMF requests into controller-specific outbound requests, maintains per-device running counts, and coordinates teardown/recovery with libsas.
- It also provides host PHY management and port association used during discovery and recovery.

Risks:
- Locking is subtle: `pm8001_queue_command()` holds `pm8001_ha->lock` across substantial work and temporarily drops/reacquires it for ATA error completion paths.
- `pm8001_abort_task()` has protocol- and chip-specific branching, with stack-local `slow_task` attached to `task->slow_task`; lifetime/race correctness depends on tight ordering.
- Several paths wait synchronously on completions (`wait_for_completion*`, `msleep`), making hang behavior sensitive to missing firmware responses.
- `pm8001_dev_gone_notify()` busy-waits on `running_req` after triggering internal aborts.
- `pm8001_open_reject_retry()` manually scans the whole CCB array and validates device-pointer provenance; that indicates previous races or stale-pointer concerns.
- `pm8001_query_task()` logs via `pr_err` unconditionally at the end, unlike the rest of the driver’s gated logging.

Study notes:
- The key conceptual bridge is `pm8001_device`: firmware talks in device IDs, while libsas talks in topology objects.
- Compare task protocols in `pm8001_deliver_command()` with the dispatch table in the header to see the full protocol surface.
- Error handling is controller/transport aware: SATA/STP recovery differs materially from SSP/SMP.

## `sources/bpf-next/drivers/scsi/pm8001/pm8001_sas.h`

Purpose: primary public header for the driver. It defines driver-wide constants, logging macros, controller dispatch ABI, HBA/PHY/port/device/CCB state structs, firmware-facing memory/queue/config table layouts, and inline CCB allocation/free helpers used by the runtime path.

Important symbols/configuration:
- Driver identity/logging: `DRV_NAME`, `DRV_VERSION`, `PM8001_*_LOGGING` bitmask flags, `pm8001_info`, `pm8001_dbg`.
- Dispatch ABI: `struct pm8001_dispatch` is the core hardware abstraction layer. Every chip-specific implementation must provide init/reset/IRQ/request/NVMD/device/PHY/error hooks matching this interface.
- Topology/runtime state: `struct pm8001_hba_info`, `pm8001_phy`, `pm8001_port`, `pm8001_device`, `pm8001_ccb_info`.
- Firmware/DMA structures: `pm8001_prd`, `mpi_mem`, `mpi_mem_req`, `inbound_queue_table`, `outbound_queue_table`, `main_cfg_table`, `general_status_table`, `fw_control_info`, `fw_control_ex`, `pm8001_fw_image_header`.
- Device-state constants: `DS_OPERATIONAL`, `DS_PORT_IN_RESET`, `DS_IN_RECOVERY`, `DS_IN_ERROR`, `DS_NON_OPERATIONAL`.
- Inline tag/CCB helpers: `pm8001_ccb_alloc()`, `pm8001_ccb_free()`, `pm8001_ccb_task_free_done()` tie block-layer request tags and reserved tags into a unified `ccb_info[]` array.

Dependencies:
- Pulls in kernel, PCI, DMA, IRQ, workqueue, blk-mq, libsas, libata, and driver-local `pm8001_defs.h`.
- Exposes external symbols from other compilation units: dispatch tables, sysfs attribute groups, thermal/fatal-dump helpers, MPI helpers, PHY-profile setters.

Integration role:
- Defines the internal ABI shared across init, SAS runtime, chip-specific transport code, firmware/IOCTL code, and sysfs/control paths.
- The `pm8001_hba_info` layout is the canonical state object threaded through nearly every callback and IRQ path.
- `struct pm8001_dispatch` is the clearest contract boundary between generic driver logic and chip-family-specific hardware programming.

Risks:
- Many firmware-visible structures use packed/raw integer layouts and magic offsets; ABI mistakes here would be silent and severe.
- `pm8001_ccb_free()` always calls `pm8001_tag_free()`, but `pm8001_tag_free()` only clears bitmap-managed reserved tags; higher tags rely on external request-tag lifecycle assumptions.
- `pm8001_hba_info` is large and mutable across IRQ, workqueue, discovery, and EH paths; lock discipline is not encoded in the types.
- The header mixes control-plane, data-plane, and firmware-dump structures, so changes can have wide blast radius.

Study notes:
- Start with `struct pm8001_hba_info` and `struct pm8001_dispatch`; together they explain most cross-file interactions.
- `union main_cfg_table` and queue-table structs are the main firmware interface definitions visible here.
- The inline CCB helpers are important for understanding how libsas tasks map onto firmware command slots and blk-mq tags.
