## `sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi.c`

- **Purpose:** This chunk is the Gaudi ASIC-specific backend for the HabanaLabs driver. It defines hardware properties, BAR/iATU setup, firmware-loading parameters, engine/QMAN bring-up and teardown, MMU programming, command-buffer parsing/patching, collective synchronization setup, interrupt/event handling, memory scrubbing, and low-level helpers for queue doorbells, DMA, and reset flows.

- **Important symbols/configuration:**
  - Firmware artifacts are hardcoded via `GAUDI_BOOT_FIT_FILE`, `GAUDI_LINUX_FW_FILE`, and `GAUDI_TPC_FW_FILE`, with `MODULE_FIRMWARE()` declarations.
  - Large constant blocks encode reset, boot, MMU, DMA, and test timeouts (`GAUDI_RESET_TIMEOUT_MSEC`, `GAUDI_MSG_TO_CPU_TIMEOUT_USEC`, `GAUDI_PLDM_*`), queue pool sizes (`GAUDI_CB_POOL_CB_CNT`, `GAUDI_CB_POOL_CB_SIZE`), and scrub/watchdog values.
  - Static topology tables are central: `gaudi_stream_master`, `gaudi_dma_assignment`, `gaudi_cq_assignment`, `gaudi_queue_type`, `gaudi_queue_id_to_engine_id`, SOB/monitor name tables, and `gaudi_state_dump_specs_props`.
  - Packet parsing is table-driven through `gaudi_packet_sizes[]` plus `validate_packet_id()`. User command buffers explicitly forbid `PACKET_MSG_PROT`, `PACKET_CP_DMA`, `PACKET_STOP`, and `PACKET_WREG_BULK`; `PACKET_LOAD_AND_EXE` is restricted.
  - `gaudi_set_fixed_properties()` fills `asic_fixed_properties` with queue metadata, memory ranges, MMU geometry, power defaults, MSI/event defaults, and user SOB/monitor allocation boundaries.

- **Dependencies visible in this chunk:**
  - Internal headers define almost all ABI-facing register/mask/layout details: `gaudiP.h`, MMU headers, `gaudi_masks.h`, `gaudi_fw_if.h`, `gaudi_reg_map.h`, and `gaudi_async_ids_map_extended.h`.
  - The file relies heavily on common Habana core services: PCI helpers (`hl_pci_*`), firmware helpers (`hl_fw_*`), MMU helpers (`hl_mmu_*`), queue helpers (`hl_hw_queue_*`), CB/job allocators (`hl_cb_*`, `hl_cs_allocate_job()`), notifier/reset plumbing, and debugfs hooks.
  - Linux kernel dependencies include PCI, firmware loading, DMA-coherent allocation, MSI IRQ registration, genpools, krefs, polling, and vm mapping.

- **Integration role:**
  - `gaudi_early_init()`, `gaudi_sw_init()`, `gaudi_hw_init()`, `gaudi_late_init()` and matching fini paths are the visible lifecycle spine.
  - Engine-specific init is split by block: PCI DMA, HBM DMA, MME, TPC, NIC, CPU queues, timestamping, and MMU. These routines write device registers directly and set capability bits in `gaudi->hw_cap_initialized`.
  - Queue submission integration is handled through `gaudi_cs_parser()`, CB validation/patching, `gaudi_ring_doorbell()`, `gaudi_add_end_of_cb_packets()`, and `gaudi_send_job_on_qman0()`.
  - Error/reporting integration is concentrated in `gaudi_handle_eqe()`, which decodes HW event IDs, maps them to ECC/QMAN/MMU/TPC/NIC handlers, and escalates to notifier or reset paths.

- **Key behaviors in the visible chunk:**
  - Security-aware behavior is pervasive. Many paths short-circuit or change programming when `fw_security_enabled` or firmware-owned iATU/reset/security bits are active.
  - Non-MMU external DMA submissions are patched into per-SG `packet_lin_dma` descriptors after host-memory pin/map; MMU mode mostly copies the CB and re-validates it.
  - Collective wait support is implemented in software with reserved SOB/monitor groups, master/slave queue roles, kref-managed SOB groups, and generated wait/signal command buffers.
  - Reset/halt logic distinguishes driver-driven hard reset vs firmware-driven reset and includes staged stop/stall/disable for every engine family before MSI shutdown.

- **Risks and sharp edges:**
  - This file is register-dense and topology-dense; wrong queue/engine index math can silently misprogram hardware.
  - Much behavior depends on capability bits in `hw_cap_initialized`; partial init or failed cleanup can leave later paths believing hardware is usable.
  - CB validation is security critical. The allowed/forbidden packet list, DMA host pinning, and patched-size accounting are all easy places for boundary or privilege bugs.
  - Several paths rely on direct register polling and fixed delays; timeout tuning is platform-specific, especially with `pldm`.
  - Collective SOB-group wraparound and kref handling are subtle; incorrect refcounting could reset synchronization objects still in use.
  - Many init helpers special-case “firmware security enabled” and “firmware does reset/iATU”; those split ownership boundaries are a common maintenance hazard.

- **Study notes:**
  - Start with the lifecycle chain: `gaudi_set_fixed_properties()` -> `gaudi_early_init()` -> `gaudi_sw_init()` -> `gaudi_hw_init()` -> `gaudi_late_init()`.
  - Then trace one engine family end-to-end, e.g. PCI DMA: `gaudi_init_pci_dma_qman()` / `gaudi_init_dma_core()` / `gaudi_ring_doorbell()` / `gaudi_test_queue()` / halt/disable helpers.
  - For submission/security, read `gaudi_validate_cb()`, `gaudi_patch_dma_packet()`, `gaudi_parse_cb_*()`, and `gaudi_add_end_of_cb_packets()` together.
  - For fault handling, `gaudi_handle_eqe()` is the central dispatcher; its helpers show how Gaudi maps raw interrupt sources into reset/notifier policy.
  - This chunk is partial and ends mid-function (`gaudi_get_fence_addr`), so fence-address mapping and any later ASIC ops table wiring are not visible here.
