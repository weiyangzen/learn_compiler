# Chunk Research: chunk_5c9a73351dd5_0001

Source path: `sources/linux/drivers/accel/habanalabs/gaudi/gaudi.c`
Line range: 1-8622

## Scope

This chunk contains the bulk of the Gaudi ASIC driver implementation: static tables, fixed property setup, PCI/BAR/iATU handling, software and hardware initialization, firmware/CPU bring-up, QMAN/DMA/MME/TPC/NIC programming, command-buffer parsing and patching, MMU setup, reset/idle handling, event processing, context setup, and the beginning of sync-stream signal/wait command-buffer helpers. The file continues past the chunk; this chunk ends in the middle of `gaudi_get_fence_addr()`.

## APIs and Entry Points

- Driver lifecycle helpers implemented here include `gaudi_early_init()`, `gaudi_early_fini()`, `gaudi_sw_init()`, `gaudi_sw_fini()`, `gaudi_hw_init()`, `gaudi_hw_fini()`, `gaudi_late_init()`, `gaudi_late_fini()`, `gaudi_suspend()`, and `gaudi_resume()`.
- PCI and memory mapping APIs include `gaudi_pci_bars_map()`, `gaudi_set_hbm_bar_base()`, `gaudi_init_iatu()`, `gaudi_mmap()`, `gaudi_dma_alloc_coherent()`, `gaudi_dma_free_coherent()`, DMA-pool alloc/free wrappers, and CPU-accessible DMA-pool wrappers.
- Queue APIs include `gaudi_ring_doorbell()`, `gaudi_pqe_write()`, `gaudi_get_int_queue_base()`, `gaudi_test_queues()`, `gaudi_test_queue()`, `gaudi_test_cpu_queue()`, `gaudi_hw_queues_lock()`, and `gaudi_hw_queues_unlock()`.
- Command-submission parsing APIs include `gaudi_cs_parser()`, `gaudi_parse_cb_mmu()`, `gaudi_parse_cb_no_mmu()`, `gaudi_parse_cb_no_ext_queue()`, `gaudi_validate_cb()`, `gaudi_patch_cb()`, `gaudi_patch_dma_packet()`, and helpers for DMA packet validation and userptr pinning.
- MMU APIs include `gaudi_mmu_init()`, `gaudi_mmu_update_asid_hop0_addr()`, `gaudi_mmu_invalidate_cache()`, `gaudi_mmu_invalidate_cache_range()`, `gaudi_read_pte()`, `gaudi_write_pte()`, `gaudi_mmu_prepare_reg()`, and `gaudi_mmu_prepare()`.
- Event and diagnostic APIs include `gaudi_handle_eqe()`, `gaudi_get_events_stat()`, `gaudi_print_irq_info()`, RAZWI/MMU/ECC/QMAN/TPC/HBM decoding helpers, `gaudi_debugfs_read_dma()`, `gaudi_is_device_idle()`, `gaudi_get_eeprom_data()`, and `gaudi_get_monitor_dump()`.
- Context and sync-stream APIs include `gaudi_ctx_init()`, `gaudi_ctx_fini()`, `gaudi_collective_wait_create_jobs()`, `gaudi_collective_wait_init_cs()`, `gaudi_get_signal_cb_size()`, `gaudi_get_wait_cb_size()`, `gaudi_get_sob_addr()`, `gaudi_gen_signal_cb()`, monitor packet helpers, and the start of `gaudi_get_fence_addr()`.

## Static Data and Constants

- Firmware names are declared for boot FIT, Linux FIT, and TPC firmware. `MODULE_FIRMWARE()` exposes all three.
- Queue topology is encoded in `gaudi_queue_type[]`, `gaudi_dma_assignment[]`, `gaudi_cq_assignment[]`, `gaudi_queue_id_to_engine_id[]`, and `gaudi_stream_master[]`.
- Packet support is centralized in `gaudi_packet_sizes[]` and `validate_packet_id()`. User command buffers may contain selected packet IDs; privileged packet types are rejected during parsing.
- Error name tables include TPC interrupt causes, QMAN error causes, QMAN arbitration error causes, sync-manager names, SOB names, monitor names, and state-dump properties.
- `struct ecc_info_extract_params` is local to ECC extraction and carries block address, memory-wrapper count, and single/double error selection.

## Initialization Control Flow

- `gaudi_early_init()` calls `gaudi_set_fixed_properties()`, validates SRAM/CFG BAR sizes, records HBM BAR geometry, detects firmware-configured iATU, initializes PCI, reads preboot status, and forces a reset if `mmHW_STATE` is dirty.
- `gaudi_sw_init()` allocates `struct gaudi_device`, builds the valid event list from `gaudi_irq_map_table`, creates a small DMA pool, allocates CPU-accessible DMA memory, creates a gen_pool over it, allocates internal QMAN PQ memory, initializes `hw_queues_lock`, and enables advertised core capabilities on `hdev`.
- `gaudi_hw_init()` marks hardware dirty, maps the HBM BAR, initializes the embedded CPU, disables clock gating, initializes SRAM/HBM scramblers, writes golden registers, initializes MMU/security, programs PCI DMA/HBM DMA/MME/TPC/NIC QMANs, enables timestamps/MSI, and then initializes CPU queues.
- `gaudi_late_init()` performs CPUCP info retrieval, adjusts NIC availability on PCI cards, asks firmware to enable PCI access, scrubs memory, fetches PSOC frequency, clears MMU page-table memory, initializes TPC memory by loading and running TPC firmware, initializes collective sync resources, prepares ASID 1, and sets the PLL profile.
- Failure paths generally unwind only the resource level reached. Hardware init failure after MSI setup disables MSI and some QMANs; full cleanup/reset is delegated to broader driver flows outside this chunk.

## Shutdown, Reset, and Halt Flow

- `gaudi_halt_engines()` stops QMAN CPs, stalls DMA/TPC/MME engines, disables QMANs, disables timestamp, and disables MSI unless reset is firmware-driven.
- `gaudi_hw_fini()` supports only hard reset. Depending on firmware security and `hard_reset_done_by_fw`, reset is either requested from firmware or performed by writing PSOC reset configuration registers. It waits for reset completion via `mmPSOC_GLOBAL_CONF_BTM_FSM`, clears initialized hardware capability bits, resets event counters, and marks the device CPU as not halted.
- `gaudi_compute_reset_late_init()` returns `-EPERM`, documenting that Gaudi does not support compute reset late init.

## Firmware and CPU Interaction

- Firmware loader setup is split between dynamic and static loader paths. Static fields point at CPU boot/status/error/version registers; dynamic loader seeds register offsets that are later replaced by firmware descriptors.
- `gaudi_init_cpu()` programs CPU PCI MSB extension when security allows and calls common firmware CPU initialization.
- `gaudi_init_cpu_queues()` programs CPU PQ/EQ/CQ addresses and lengths, signals queue initialization, interrupts firmware through GIC or dynamic register offsets, polls for host-ready status, and refreshes firmware application boot status bits.
- `gaudi_send_cpu_message()`, `gaudi_send_heartbeat()`, `gaudi_get_eeprom_data()`, and `gaudi_get_monitor_dump()` are no-ops if CPU queues were not initialized.

## QMAN and Engine Programming

- Separate init helpers configure PCI DMA, HBM DMA, MME, TPC, and NIC QMANs. They program PQ bases/sizes/PI/CI, CP DMA offsets, sync-manager message bases, global error reporting, arbitration error reporting, watchdog timeout, trust/protection settings, and QMAN enable bits.
- PCI DMA queues map to external queues and completion queues; HBM DMA/MME/TPC/NIC queues use preallocated internal PQ memory.
- NIC initialization respects `hdev->nic_ports_mask`; disabled ports are skipped and not marked in `hw_cap_initialized`.
- Stop/disable helpers are split by engine class. Stop helpers set CP/PQF/CQF stop bits; disable helpers clear QMAN global config registers.
- `gaudi_ring_doorbell()` contains a large queue-id switch mapping every software queue ID to a hardware PI register, including CPU queue interrupt signaling. It rejects invalid or unavailable NIC/CPU queues.

## Command Buffer Parsing and Patching

- External queues are parsed. Internal queue submissions are not packet-parsed but their CB address must fall in SRAM, DRAM user range, or host PMMU range; NIC internal queues are additionally checked against initialized NIC capability bits.
- In MMU mode, user CBs are copied into a kernel CB, validated in-place, and extra completion/MSI packet space may be appended.
- Without MMU, DMA packets involving host memory cause user memory to be pinned and DMA mapped. DMA packets are patched into one or more `PACKET_LIN_DMA` descriptors according to the SG table, merging contiguous SG segments up to `DMA_MAX_TRANSFER_SIZE`.
- Privileged packets rejected from user CBs include `PACKET_MSG_PROT`, `PACKET_CP_DMA`, `PACKET_STOP`, and `PACKET_WREG_BULK`. `PACKET_LOAD_AND_EXE` is accepted only when its destination field does not request load-and-execute.
- `gaudi_add_end_of_cb_packets()` pads with NOPs up to the completion area, writes a protected completion message, and writes an MSI request packet.

## Memory, Scrubbing, and Debug DMA

- Coherent DMA addresses are shifted by `HOST_PHYS_BASE` before being exposed to device firmware/hardware; free paths subtract the same offset.
- `gaudi_alloc_cpu_accessible_dma_mem()` retries allocations until the whole CPU-accessible range has identical high address extension bits, because the embedded CPU uses a single extension register.
- `gaudi_scrub_device_mem()` waits for device idle, scrubs SRAM through `gaudi_memset_device_memory()`, and scrubs DRAM through direct DMA core memset operations across all DMA channels.
- `gaudi_debugfs_read_dma()` locks hardware queues, selects an idle PCI DMA engine, stops its QMAN CPs, temporarily enables DMA core protection bypass, transfers device memory to a 2 MiB host buffer in chunks, restores protection/configuration, and unlocks.

## MMU State

- Fixed properties define PMMU/HPMMU/DMMU address ranges, page sizes, hop shifts/masks, and page-table/cache-management regions.
- `gaudi_mmu_init()` configures each ASID hop0 physical address, sets cache-management base registers, invalidates caches, enables upstream MMU and SPI mask, writes hop configuration, initializes `gaudi->mmu_cache_inv_pi`, and marks `HW_CAP_MMU`.
- `gaudi_mmu_prepare()` writes ASID into non-secure properties and ARUSER/AWUSER registers for DMA, TPC, MME, NIC, and PSOC trace paths. NIC MMU properties are programmed only for initialized NICs.
- Range invalidation falls back to full invalidation because Gaudi has no range invalidation.

## Event and Error Handling

- `gaudi_handle_eqe()` is the central event dispatcher. It validates event type, increments per-reset and aggregate counters, classifies events, prints diagnostics, optionally extracts ECC/RAZWI/MMU/QMAN/TPC/HBM details, unmasks IRQs when recoverable, sends notifier events, and conditionally requests reset.
- Fatal/double ECC, GIC/AXI/L2/PLL, HBM SPI0, firmware alive, device reset request, packet queue out-of-sync, and selected RAZWI events route to reset handling.
- Correctable/single ECC, MMU page fault/write-permission, QMAN/core errors, TPC errors without QM-reset cause, bus-monitor/SPMU, NIC SEI, DMA_IF SEI, and clock-throttling events generally notify and unmask without immediate reset.
- QMAN error handling can capture undefined-opcode context by reading CQ configuration and last PQEs under the hardware queue lock when stop-on-error is enabled.
- RAZWI decoding maps MMU initiator IDs to engine names and engine IDs; DMA initiators need additional DMA core error-cause reads to disambiguate paired DMA engines.

## Collective and Sync-Stream State

- Collective-capable queues are identified by `get_collective_mode()`: external queues are masters; DMA5, TPC7, and NIC queues are slaves.
- `gaudi_collective_init()` initializes SOB groups, resets their hardware SOBs, maps per-stream collective SOB IDs into slave queue sync properties, and creates a master SOB mask from initialized NIC capabilities plus the reduction engine bit.
- `gaudi_collective_wait_create_jobs()` validates the wait queue as master, supports only DMA5 or TPC7 as reduction engines, creates one master job and slave jobs for enabled NICs plus the reduction queue, and stores encapsulated signal offsets when applicable.
- `gaudi_collective_wait_init_cs()` resolves the signal SOB/value, protects the signal SOB via kref, generates master wait CBs and slave wait/signal CBs, manages SOB-group reference counts and wraparound, and drops the signal fence.
- Signal and wait helper generation begins in this chunk. `gaudi_gen_signal_cb()` emits a W_S SOB increment `PACKET_MSG_SHORT`; monitor arm/fence helper construction appears after it.

## State Mutations

- `hdev->asic_prop` is extensively populated with queue properties, address ranges, MMU geometry, firmware/reset defaults, power defaults, event counts, queue/CQ/SOB/monitor bases, and device capabilities.
- `gaudi->hw_cap_initialized` is the main hardware state bitmap and gates idempotent init, teardown, event paths, MMU prep, NIC availability, and CPU-message behavior.
- `gaudi->internal_qmans[]` stores per-internal-queue PQ kernel address, DMA address, and size.
- `gaudi->collective_props` tracks SOB groups, current group index, next SOB value per stream, and master SOB masks.
- Event counters live in `gaudi->events_stat[]` and `gaudi->events_stat_aggregate[]`.
- `hdev->captured_err_info.undef_opcode` is populated by QMAN stop-on-error handling.
- Clock throttling state is updated under `hdev->clk_throttling.lock`.

## Dependencies

- Local headers provide Gaudi register maps, masks, firmware interface definitions, queue IDs, event IDs, and ASIC-specific structures: `gaudiP.h`, `mmu_general.h`, `mmu_v1_1.h`, `gaudi_masks.h`, `gaudi_fw_if.h`, `gaudi_reg_map.h`, and `gaudi_async_ids_map_extended.h`.
- Common habanalabs infrastructure supplies PCI helpers, firmware helpers, command buffer/job/userptr helpers, MMU mapping, state dump, debugfs, IRQ handling, notifier/reset handling, and queue operations.
- Kernel subsystems used include PCI/MSI, firmware loading, DMA coherent/pool allocation, gen_pool, kref, spinlock/mutex primitives, VM mapping, scatter-gather DMA, polling/time APIs, and device logging.
- Hardware register access depends on `RREG32`, `WREG32`, `WREG32_FIELD`, `RMWREG32`, `WREG32_OR`, `WREG32_AND`, and direct BAR `readq()/writeq()`.

## Risks and Edge Cases

- The driver relies on many hard-coded register offsets, queue ID ranges, and special-case topology mappings; queue enum or register-map drift can silently misroute doorbells, QMAN setup, or event attribution.
- `gaudi_get_patched_cb_extra_size()` and CB patching assume packet size tables and parsed sizes stay synchronized with packet structures. Any mismatch can under-allocate patched CB space.
- No-MMU DMA patching depends on successful host pinning and DMA mapping; zero-size DMA bypasses most validation by design.
- `gaudi_debugfs_read_dma()` temporarily alters DMA/QMAN protection and stop bits; failure paths restore local settings, but concurrent hardware activity is controlled only by the hardware queue lock and idle checks.
- Reset paths differ substantially for secure firmware, firmware-performed reset, PLDM, and driver-performed reset; partial initialization failures may leave only a subset of engines disabled before higher layers reset.
- Many functions return success when a capability is absent, especially CPU queue and MMU-dependent helpers. Callers must interpret "not initialized" as intentionally skipped behavior.
- Event handling can both notify and reset. Incorrect event classification could either mask serious hardware errors or force unnecessary hard resets.
- This chunk ends before several sync-stream helper functions finish, so behavior around fence address completion, monitor packet construction, wait CB generation, SOB reset, event enabling, and final function-pointer registration must be verified in later chunks.

## Unresolved Cross-Chunk References

- `gaudi_get_fence_addr()` starts at line 8578 and is incomplete at line 8622. The remaining queue cases, NIC handling, final address calculation, and error behavior are outside this chunk.
- `gaudi_add_mon_pkts()` and `gaudi_gen_wait_cb()` are declared and called in this chunk but implemented after line 8622.
- `gaudi_reset_sob()`, `gaudi_get_device_time()`, event enabling/ack helpers, PLL mapping, monitor validation/printing/state-dump initialization, DRAM/binning helpers, RAZWI post-check, VRM sysfs attributes, `gaudi_funcs`, and `gaudi_set_asic_funcs()` are outside this chunk.
- `gaudi_init_security()`, `gaudi_ack_protection_bits_errors()`, `gaudi_get_hw_block_id()`, `gaudi_block_mmap()`, and Coresight helpers are referenced directly or through later function-pointer registration but are not defined in this chunk.
- The final mapping from these static functions into `struct hl_asic_funcs` occurs after this chunk, so consumers of each API are inferred from names and later `rg` results rather than visible registration within the requested line range.
