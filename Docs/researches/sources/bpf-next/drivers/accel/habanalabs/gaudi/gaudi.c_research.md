# Research: sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi.c/chunk-6b0684ca54f4-00001-of-00002_research.md` |
| 2 | 262144-280419 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi.c/chunk-6b0684ca54f4-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-6b0684ca54f4-00001-of-00002`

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

### Chunk 2: `chunk-6b0684ca54f4-00002-of-00002`

## `sources/bpf-next/drivers/accel/habanalabs/gaudi/gaudi.c`

This chunk is the backend wiring for Gaudi-specific queue/fence addressing, wait-command generation, state-dump formatting, a small sysfs exposure, and the final `hl_asic_funcs` vtable registration. It looks like the lower-level “ASIC personality” layer that binds generic Habanalabs core code to Gaudi register layouts and behaviors.

Important symbols and behavior:
- The opening switch tail maps Gaudi queue IDs, especially NIC queues, to `CP_FENCE2_RDATA_*` MMIO offsets and returns `CFG_BASE + offset`; this is part of fence-address resolution used by wait packet generation.
- `gaudi_add_mon_pkts()` emits three monitor configuration “msg short” packets for low address, high address, and payload, using `mmSYNC_MNGR_*` register layout and `mon_id`.
- `gaudi_gen_wait_cb()` builds a wait command buffer by resolving the fence address, programming monitor packets, arming the monitor, and appending a fence packet.
- `gaudi_reset_sob()` clears a sync object register and reinitializes its `kref`; `gaudi_get_device_time()` reads a 64-bit device timestamp from split upper/lower PSOC registers.
- `gaudi_map_pll_idx_to_fw_idx()` translates public Gaudi PLL IDs to firmware indices.
- `gaudi_gen_sync_to_engine_map()` and helpers read engine sync-object configuration registers and populate a hash table mapping sync IDs to TPC/MME/DMA engines for diagnostics/state dump.
- `gaudi_monitor_valid()`, `gaudi_fill_sobs_from_mon()`, `gaudi_print_single_monitor()`, and `gaudi_print_fences_single_engine()` format monitor/fence state into textual dumps.
- `infineon_ver_show()` exposes `cpucp_info->infineon_version` through sysfs, and `gaudi_add_device_attr()` registers device clock and VRM-related attributes.
- `gaudi_funcs` is the central dispatch table connecting the core driver to all Gaudi implementations; `gaudi_set_asic_funcs()` installs it into `hdev`.

Dependencies and integration role:
- Heavy dependence on register-definition macros (`mm*`), MMIO accessors (`RREG32`, `WREG32`), bitfield helpers (`FIELD_GET`), Linux allocation/hash/kref/sysfs APIs, and many Habanalabs core helpers such as `hl_snprintf_resize`, `hl_state_dump_free_sync_to_engine_map`, `hl_sync_engine_to_string`, `hl_sysfs_add_dev_clk_attr`, and DMA/MMU helpers.
- This code integrates three subsystems visible in the chunk: command submission/waiting, debug/state-dump introspection, and platform registration through `struct hl_asic_funcs`.

Risks and noteworthy edges:
- `gaudi_print_fences_single_engine()` allocates `statuses` with `SP_ENGINE_NUM_OF_QUEUES` elements but fills it using `SP_ENGINE_NUM_OF_FENCES`; if those properties differ, this is an out-of-bounds write/read risk.
- Several hooks are intentionally stubbed or disabled here: `gaudi_get_hw_block_id()`/`gaudi_block_mmap()` return `-EPERM`, `gaudi_ack_mmu_page_fault_or_access_error()` returns `-EINVAL`, and some setters/activity hooks return `0` without visible work. Callers must tolerate these no-op or unsupported paths.
- Queue-to-NIC offset derivation depends on enum ordering and bit-shift arithmetic like `(queue_id - base) >> 2`; any enum layout drift would silently misaddress hardware registers.
- `gaudi_add_sync_to_engine_map_entry()` silently ignores `0` and `0xffffffff` register values, treating them as invalid/unconfigured sync-object pointers.

Study notes:
- Follow the wait path starting at `gaudi_gen_wait_cb()` to understand how fence waiting is encoded into device command buffers.
- The state-dump path is self-contained in this chunk: init via `gaudi_state_dump_init()`, map generation via `gaudi_gen_sync_to_engine_map()`, then human-readable dump formatting via the monitor/fence printers.
- The `gaudi_funcs` table is the quickest index for the full Gaudi backend surface area; every major runtime operation is discoverable from that single struct.
