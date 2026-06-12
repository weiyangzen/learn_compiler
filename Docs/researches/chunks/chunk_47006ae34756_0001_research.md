# Chunk Research: chunk_47006ae34756_0001

Source path: `sources/linux/drivers/accel/habanalabs/gaudi2/gaudi2.c`
Line range: 1-7350

## Scope and Purpose

This chunk is the front half of the Gaudi2 ASIC implementation file for the HabanaLabs accelerator driver. It defines most of the static topology, event, register-base, queue, ARC, decoder, MMU, RAZWI, and error-description tables, then implements the early software/hardware lifecycle through PCI setup, firmware/CPU queue bring-up, binning, MMU initialization, QMAN/engine initialization, MSI-X setup, reset/fini paths, queue enable checks, command-submission address validation, heartbeat delivery, and the beginning of KDMA/test-queue helpers.

The chunk ends inside `gaudi2_qman_set_test_mode()`, so the queue self-test flow that calls this helper is only partially visible here.

## APIs and Entry Points

Externally visible or cross-file APIs in this range include:

- `gaudi2_iterate_tpcs()`: iterates enabled TPCs using `asic_prop.tpc_enabled_mask`, including the PCI TPC special case, and calls an `iterate_module_ctx` callback.
- `gaudi2_is_hmmu_enabled()`: reports whether a specific dcore/HMMU capability bit is initialized.
- Exported data arrays such as `gaudi2_engine_id_str`, `gaudi2_queue_id_str`, `gaudi2_qm_blocks_bases`, `gaudi2_dma_core_blocks_bases`, `gaudi2_mme_acc_blocks_bases`, `gaudi2_rot_blocks_bases`, and `edma_stream_base`.

The main ASIC lifecycle functions implemented in this chunk are static but are intended to be wired into the Gaudi2 `hl_asic_funcs` table later in the file:

- Property/setup: `gaudi2_set_fixed_properties()`, `gaudi2_set_dram_properties()`, `gaudi2_set_binning_masks()`, `gaudi2_set_pci_memory_regions()`.
- Lifecycle: `gaudi2_early_init()`, `gaudi2_early_fini()`, `gaudi2_sw_init()`, `gaudi2_sw_fini()`, `gaudi2_late_init()`, `gaudi2_late_fini()`, `gaudi2_hw_init()`, `gaudi2_hw_fini()`, `gaudi2_suspend()`, `gaudi2_resume()`.
- Interrupts and queues: `gaudi2_enable_msix()`, `gaudi2_disable_msix()`, `gaudi2_ring_doorbell()`, `gaudi2_pqe_write()`, `gaudi2_send_cpu_message()`, `gaudi2_cs_parser()`.
- MMU: `gaudi2_mmu_init()`, `gaudi2_mmu_invalidate_cache()`, `gaudi2_mmu_invalidate_cache_range()`.
- Engine control: `gaudi2_set_engines()`, plus TPC/MME/EDMA stall/resume and ARC run/halt helpers.
- DMA allocation wrappers: `gaudi2_dma_alloc_coherent()`, `gaudi2_dma_free_coherent()`, `gaudi2_dma_pool_zalloc()`, `gaudi2_dma_pool_free()`, `gaudi2_cpu_accessible_dma_pool_alloc()`, `gaudi2_cpu_accessible_dma_pool_free()`.
- Internal memory helpers visible by prototype but completed later: `gaudi2_memset_device_memory()`, `gaudi2_mmu_scramble_addr()`, and `gaudi2_mmu_descramble_addr()`.

## Static Data and Maps

Lines 1-2566 are dominated by constants, hardware masks, descriptors, and lookup tables. Important maps include:

- RAZWI initiator descriptors for common engines and MME sub-initiators, keyed by AXUSER coordinates, router base, engine id, and printable engine name.
- Binning and cluster maps: HBM/HIF masks, EDMA-to-HBM cluster mapping, XBAR-edge-to-HBM cluster mapping, and full masks for TPC/HIF/decoder presence.
- Queue/event maps: `gaudi2_qman_async_event_id`, `gaudi2_dma_core_async_event_id`, queue-id-to-engine-id, queue-id-to-QMAN-base, queue-id-to-ARC-id, TPC-id-to-queue-id, rotator-id-to-queue-id, and engine-id-to-local-id arrays.
- Register-base maps for ARCs, ARC DCCM, QMANs, DMA cores, MME ACCs, TPC CFG/EML CFG blocks, and rotators.
- Error/cause strings for QMAN, ARC, CPU, decoder, rotator, TPC, MME, DMA/KDMA core, PMMU/HIF fatal, AXI drain, PCIe address decode, HBM, SM, and MMU SPI/SEI interrupts.
- Special-block iterator configuration: `gaudi2_special_blocks`, block types to skip, and PSOC/CPU block ranges skipped for security/global-error iteration.
- Decoder MSI-X names and router-id tables for RAZWI source interpretation.

These tables are a dependency hub for later interrupt decoding, RAZWI reporting, engine init, queue routing, capability checks, and state dump code outside this chunk.

## Control Flow

Initialization starts by setting fixed device properties. `gaudi2_set_fixed_properties()` allocates `hw_queues_props`, marks hardware and CPU queues, configures SRAM/DRAM/host virtual address ranges, PMMU/DMMU page-table geometry, reserved VA ranges, CQ/SOB/MON bases, interrupt IDs, supported features, and default card metadata. It calls `set_dram_properties()` early because HMMU page-table placement is needed before firmware CPUCP info is available.

Binning is split by resource. DRAM binning adjusts functional HBM count and DRAM page size; EDMA and XBAR-edge binning mark faulty DRAM clusters; TPC binning validates at most one cluster-binned TPC and bins substitute TPC queues; decoder binning disables the PCIe VDEC1 substitute path when needed. After CPUCP handshake, `gaudi2_cpucp_info_get()` overwrites user/default masks with firmware-reported masks, recomputes DRAM properties, applies binning masks, and stores max power.

Early init validates PCI BAR sizes, decides whether iATU is handled by firmware or driver, initializes PCI, reads preboot status, and resets dirty hardware before continuing. Software init allocates `struct gaudi2_device`, builds the valid hardware-event list, seeds MME LFSR values, creates the small DMA pool, allocates CPU-accessible DMA memory with ARC address-extension constraints, creates a gen_pool, allocates the virtual MSI-X doorbell page, initializes user-mapped blocks and user interrupt descriptors, configures special-block iteration, and allocates queue-test messages.

Hardware init marks `mmHW_STATE` dirty, maps the HBM BAR to DRAM, initializes firmware/CPU components, KDMA, CPU queues, CPUCP info, PMMU/HMMUs, PDMA/EDMA/QMANs, sync manager, TPCs, MMEs, rotators, decoders, timestamp, coresight, and MSI-X. Failure after coresight/MSI-X setup disables QMANs and timestamp.

Late init enables PCI access through firmware, fetches PSOC frequency, clears HMMU page tables in HBM with KDMA, derives active ARC masks from initialized queues and NIC/TPC capabilities, scrubs enabled ARC DCCM regions, and initializes security protection. Late fini releases hwmon resources.

Reset/fini control first halts/stalls engines unless reset is firmware-only or CPLD shutdown. Hard reset disables MSI-X and either asks firmware to reset or writes PSOC reset registers. Soft reset can be firmware-driven or driver-driven; the driver path installs temporary range registers to block engine/QMAN/SM access and triggers `mmPSOC_RESET_CONF_SOFT_RST`. After reset it waits for preboot readiness or BTM indication, then clears capability masks so later init paths reconfigure the affected hardware.

Queue submission paths validate whether a queue is initialized, write doorbells either to QMAN PI registers or CPU queue PI plus GIC host PI update, and copy PQEs as two 64-bit words. CPU messages short-circuit successfully if CPU queues are unavailable; otherwise they route through `hl_fw_send_cpu_message()`.

The visible KDMA helper path arms a sync-manager CQ monitor, programs KDMA source/destination/completion registers, commits a linear DMA or memset operation, polls the reserved KDMA completion CQ entry, halts KDMA on timeout, and advances the CQ consumer index.

## State and Side Effects

Major state initialized or mutated in this chunk includes:

- `hdev->asic_prop`: queue properties, memory ranges, MMU layouts, binning masks, capability defaults, interrupt IDs, reserved SOB/MON/CQ ranges, power/card info, decoder/TPC/EDMA/HMMU enabled masks, special-block configs, and PCI region metadata.
- `hdev->asic_specific`: allocated as `struct gaudi2_device`, then populated with hardware event IDs, LFSR seeds, CPUCP callback, DMA/doorbell state, scratchpad bus address, current DRAM BAR address, and capability masks.
- Capability masks: `hw_cap_initialized`, `tpc_hw_cap_initialized`, `dec_hw_cap_initialized`, `nic_hw_cap_initialized`, `active_hw_arc`, `active_tpc_arc`, and `active_nic_arc`.
- Firmware loader state: preload status registers, firmware image names, dynamic CPU register defaults, boot timeouts, CPU queue addresses, and CPU app security status snapshots.
- DMA resources: `hdev->dma_pool`, `hdev->cpu_accessible_dma_mem`, `hdev->cpu_accessible_dma_address`, `hdev->cpu_accessible_dma_pool`, virtual MSI-X doorbell allocation, and per-test-queue DMA messages.
- Interrupt resources: PCI MSI-X vectors, completion/event/user/TPC/unexpected/decoder/EQ-error IRQ registrations, affinity hints, and user interrupt descriptors.
- Device registers: extensive writes through `WREG32`, `RMWREG32`, and `RMWREG32_SHIFTED` configure iATU, PMMU/HMMU, QMAN PQ/CP/PQC/global registers, DMA cores, sync manager, decoder bridge control, MME ACC, TPC config, timestamp, reset, ARC halt/run, and engine stalls.

## Dependencies

This chunk depends on Gaudi2 private headers and generated hardware register maps: `gaudi2P.h`, `gaudi2_masks.h`, `gaudi2_special_blocks.h`, MMU headers, packet definitions, register maps, async event maps, and ARC common packets.

It calls many common HabanaLabs driver helpers and kernel APIs, including PCI BAR/iATU helpers, firmware/preboot/CPUCP messaging, DMA coherent and DMA pool allocation, gen_pool APIs, MSI-X and IRQ APIs, hwmon release, Coresight init, security init, polling helpers, CQ pointer helpers, MMU memory-range helpers, and register access macros.

Correct behavior also depends on constants and structures defined outside this chunk: `struct gaudi2_device`, `gaudi2_irq_map_table`, `gaudi2_mme_ctrl_lo_blocks_bases`, queue/engine/CPU/HW capability enums, reserved SOB/MON/CQ IDs, firmware component flags, and MMU operation flags.

## Risks and Edge Cases

Binning and mask arithmetic are sensitive to table sizes and enum ordering. Many arrays use designated indices keyed by hardware enum values, and queue/engine capability checks assume groups of four queues per QMAN. A new queue, engine, TPC, decoder, ARC, or NIC enum must be reflected across several tables or queue enable, interrupt routing, and reset paths can silently disagree.

DRAM/MMU configuration is tightly coupled to Gaudi2 hardware workarounds. The DRAM page size is scaled by `GAUDI2_COMPENSATE_TLB_PAGE_SIZE_FACTOR`, HMMU page tables are reserved inside HBM, and DMMU invalidation range addresses are scrambled by a helper defined later. Incorrect page-size or scramble assumptions can invalidate the wrong range or place page tables over firmware/NIC scratchpad regions.

Reset behavior has several firmware-state corner cases. The hard-reset path handles preboot-only, Linux/bootfit, firmware-driven reset, driver-driven reset, heartbeat reset, dirty hardware, and PLDM-specific timeout scaling. A wrong `fw_components`, `hard_reset_done_by_fw`, or CPU initialized decision can send reset commands to firmware that is not able to respond.

Interrupt setup has many cleanup labels. One visible issue candidate is that the `free_event_irq` error path in `gaudi2_enable_msix()` frees the event queue IRQ using `cq` instead of `&hdev->event_queue`, while normal teardown uses `&hdev->event_queue`. This should be checked against later patches or local history before treating it as an active bug.

`gaudi2_validate_cb_address()` allows host physical addresses only when PMMU is not initialized and either there is no PCI device or no IOMMU mapping. This is a narrow fallback path; address validation behavior changes once PMMU or IOMMU state changes.

Several helpers assume initialized capability masks before touching hardware. For example, QMAN stop/stall/disable loops skip by capability bits; if a capability bit is stale after reset, a live block may be missed or an isolated/binned block may be accessed.

PLDM mode changes timeouts substantially and limits ASID initialization to eight entries. This is intentional for simulation but means PLDM behavior is not equivalent to real hardware.

## Unresolved Cross-Chunk References

- `gaudi2_qman_set_test_mode()` starts at line 7342 and is cut off at line 7350. The restore path and all callers in the queue-test logic are in the next chunk.
- `gaudi2_memset_device_memory()` is declared and called for MMU page-table clearing, but its implementation appears later in the file.
- `gaudi2_mmu_scramble_addr()` and `gaudi2_mmu_descramble_addr()` are declared here; range invalidation uses the scramble helper in this chunk, while both implementations and later users are outside this range.
- The final `gaudi2_funcs` wiring that exposes these static helpers through `hdev->asic_funcs` is outside this chunk.
- Interrupt/error handling tables are defined here, but many consumers that decode events, RAZWI, MMU faults, global errors, idle state, and state dumps appear in later chunks.
- NIC initialization is not visible here; this chunk only stops/disables/resets NIC QMAN capability state and respects `nic_ports_mask`/`nic_hw_cap_initialized`.
- Several helper references are defined elsewhere in the driver: security range-register programming, Coresight, firmware CPUCP protocol, queue-test submission, idle-status helpers, state-dump specs, and device memory access.
