# Research: sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2.c/chunk-5013e919b2d1-00001-of-00002_research.md` |
| 2 | 262144-412991 | `Docs/researches/chunks/sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2.c/chunk-5013e919b2d1-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5013e919b2d1-00001-of-00002`

## `sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2.c`

Partial file view of the main Gaudi2 ASIC backend for the HabanaLabs kernel driver. In this chunk it handles most of device bring-up/teardown and topology description: BAR/iATU setup, fixed property population, firmware/CPU queue handshake, MMU init and invalidation, queue manager and engine init, MSI-X wiring, reset/halt flow, user-mapped blocks, and large static tables that translate queue/engine/ARC/router/register identities into concrete register bases and event IDs.

Important symbols/configuration:
- Global tuning macros define reset, poll, MMU, decoder, DMA, and PLDM-specific timeouts, CB pool sizing, HBM scrambler geometry, and engine masks such as `GAUDI2_TPC_FULL_MASK`, `GAUDI2_HIF_HMMU_FULL_MASK`, `GAUDI2_DECODER_FULL_MASK`.
- Static topology tables are central:
  - `common_razwi_info[]`, `mme_razwi_info[]` map initiator coordinates/router blocks to engine IDs/names.
  - `gaudi2_qman_async_event_id[]`, `gaudi2_dma_core_async_event_id[]` map queues/cores to async event IDs.
  - `gaudi2_queue_id_to_engine_id[]`, `gaudi2_queue_id_to_arc_id[]`, `gaudi2_tpc_engine_id_to_tpc_id[]`, `gaudi2_mme_engine_id_to_mme_id[]`, `gaudi2_edma_engine_id_to_edma_id[]` are the driver’s enum-translation backbone.
  - `gaudi2_qm_blocks_bases[]`, `gaudi2_arc_blocks_bases[]`, `gaudi2_arc_dccm_bases[]`, `gaudi2_dma_core_blocks_bases[]`, `gaudi2_tpc_cfg_blocks_bases[]`, `gaudi2_tpc_eml_cfg_blocks_bases[]`, `gaudi2_mme_ctrl_lo_blocks_bases[]`, `gaudi2_rot_blocks_bases[]` bind logical IDs to MMIO blocks.
  - Error-cause string tables (`gaudi2_qman_error_cause`, `gaudi2_tpc_interrupts_cause`, `gaudi2_mmu_spi_sei`, etc.) support diagnostics/reporting.
- Bring-up path is layered:
  - `gaudi2_set_fixed_properties()` seeds `asic_fixed_properties`, queue props, MMU geometry, reserved VA ranges, queue capabilities, and default addresses.
  - `gaudi2_set_dram_properties()` derives HBM size/page geometry, DMMU range, HMMU page-table location, and EDMA PQ addresses, using binning and the x16 TLB workaround.
  - `gaudi2_early_init()`, `gaudi2_sw_init()`, `gaudi2_hw_init()`, `gaudi2_late_init()` split PCI/bootstrap, software allocation, hardware programming, and post-boot setup.
- Binning/redundancy logic is explicit:
  - `gaudi2_set_tpc_binning_masks()`, `gaudi2_set_dec_binning_masks()`, `gaudi2_set_dram_binning_masks()`, `gaudi2_set_edma_binning_masks()`, `gaudi2_set_xbar_edge_enable_mask()`, `gaudi2_set_cluster_binning_masks()` translate FW/user masks into enabled masks and substitute-resource behavior.
- MMU support is substantial:
  - `gaudi2_pci_mmu_init()`, `gaudi2_dcore_hmmu_init()`, `gaudi2_mmu_init_common()`, `gaudi2_mmu_update_asid_hop0_addr()`, `gaudi2_mmu_invalidate_cache()` and `_range()` program PMMU/HMMUs, hop layout, and cache invalidation.
- Engine/QMAN init is modular:
  - `gaudi2_init_qman_*`, `gaudi2_init_dma_core()`, `gaudi2_init_pdma()`, `gaudi2_init_edma()`, `gaudi2_init_sm()`, `gaudi2_init_tpc()`, `gaudi2_init_mme()`, `gaudi2_init_rotator()`, `gaudi2_init_dec()`.
  - `gaudi2_arm_monitors_for_virt_msix_db()` and `gaudi2_prepare_sm_for_virt_msix_db()` implement the virtual MSI-X doorbell path via sync objects and monitors.
- Reset/stop control is broad:
  - `gaudi2_halt_engines()`, `gaudi2_hw_fini()`, `gaudi2_execute_hard_reset()`, `gaudi2_execute_soft_reset()`, `gaudi2_stop_*`, `gaudi2_disable_*`, `gaudi2_halt_arcs()`, `gaudi2_reset_arcs()`.

Dependencies visible in the chunk:
- Internal headers provide all ASIC-specific enums, masks, register bases, packet layouts, MMU constants, and special-block metadata.
- Linux kernel subsystems used directly: PCI/MSI-X, DMA coherent memory, DMA pools, gen_pool, hwmon hooks, IOMMU checks, IRQ request/free, random, sleeps, and bitops.
- Heavy reliance on common Habana core helpers/macros: `hl_pci_*`, `hl_fw_*`, `hl_poll_timeout*`, `hl_cpu_accessible_dma_pool_*`, `hl_asic_dma_*`, `HL_USR_INTR_STRUCT_INIT`, `WREG32/RREG32/RMWREG32`, `kmalloc_objs/kzalloc_objs`.

Integration role:
- This file appears to be the Gaudi2-specific implementation behind the generic `hl_device`/`asic_funcs` interface. It converts generic driver lifecycle events into exact register programming and firmware messaging for Gaudi2, and owns the authoritative hardware topology used by queue submission, interrupts, MMU, reset, and debug/error reporting.
- It also bridges software-visible abstractions to hardware routing: queue IDs to QMAN blocks, queues to ARC owners, engine IDs to MMIO blocks, and decoder interrupts to sync-manager generated MSI-X writes.

Risks and notable study points:
- The file is table-heavy and highly coupled to enum ordering. Any drift between enums in headers and these arrays will silently misroute queues, interrupts, or register accesses.
- Binning logic uses hardcoded substitute resources (`TPC6`, `DCORE3 EDMA1`, `PCIE_VDEC1`, fixed DRAM/HMMU masks). That is efficient but brittle: it assumes a specific redundancy model rather than masking arbitrary failed units directly.
- `gaudi2_enable_msix()` has an error-path mismatch in the visible code: after decoder IRQ setup failure it jumps to `free_event_irq`, but that label calls `free_irq()` for the event-queue vector with `cq` instead of `&hdev->event_queue`. That looks like a real cleanup bug.
- `gaudi2_init_scrambler_hbm()` is empty in this chunk, while address scrambling helpers are declared and used elsewhere; the final scrambler story is incomplete in the visible portion.
- `gaudi2_special_block_skip()` currently always returns `false`; skipping behavior is driven only by static type/range filters here.
- `gaudi2_send_job_to_kdma()` is an important internal primitive reused for DCCM scrubbing and device memory clears; its CQ/monitor setup is worth tracing further because it couples KDMA completion to reserved SOB/monitor/CQ IDs.
- The chunk ends mid-function in `gaudi2_qman_set_test_mode()`, so any later test-mode behavior, remaining hardware init, or parser/runtime logic is outside this partial view.

### Chunk 2: `chunk-5013e919b2d1-00002-of-00002`

## `sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2.c` (chunk)

**Purpose**
This chunk is the mid/late core of the Gaudi2 ASIC driver implementation. It covers bring-up/self-test paths, engine-idle inspection, MMU/ASID programming, extensive event/error handling for firmware EQ entries, memory scrubbing helpers, per-context setup/teardown, command-buffer packet generation, address scrambling for DRAM MMU mappings, and the final `hl_asic_funcs` vtable wiring that exposes the ASIC-specific implementation to the common Habanalabs core.

**Important symbols / configuration**
- Queue self-test:
  - `gaudi2_test_queue_*`, `gaudi2_test_queues()`, `gaudi2_test_cpu_queue()`.
  - Uses SOBs starting at `hdev->asic_prop.first_available_user_sob[0]` and sends `PACKET_MSG_SHORT` via `hl_hw_queue_send_cb_no_cmpl()`.
- Idle-state probes:
  - `gaudi2_get_{edma,pdma,nic,mme,tpc,decoder,rotator}_idle_status()`, aggregated by `gaudi2_is_device_idle()`.
  - Read hardware status registers directly with `RREG32`; optionally fill engine masks and formatted diagnostics via `hl_engine_data_sprintf()`.
- MMU preparation:
  - `gaudi2_mmu_prepare()`, `gaudi2_mmu_shared_prepare()`, `gaudi2_mmu_dcore_prepare()`, `gaudi2_arc_mmu_prepare_all()`, TPC/VDEC/ARC helpers.
  - Programs ASID/MMU-bypass state into many block-local AXUSER registers; validates ASID against `DCORE0_HMMU0_STLB_ASID_ASID_MASK`.
- Event handling:
  - Central dispatcher `gaudi2_handle_eqe()`.
  - Many per-block handlers: QMAN/QM SEI, RAZWI, ECC, MMU SPI/SEI, HBM SEI, PCIe, sync-manager, MME/TPC/ROT/DEC, ARC, clock-throttling, firmware queue sync faults.
  - Uses `gaudi2_irq_map_table[event_type]` metadata, `event_mask` notifier bits, and reset escalation via `hl_device_cond_reset()`.
- Memory scrub / memset:
  - `gaudi2_memset_device_memory()`, `gaudi2_scrub_device_mem()`, `gaudi2_scrub_device_dram()`.
  - Builds `PACKET_LIN_DMA` memset packets, runs them on EDMA queues in “test mode”, and tracks completion with a SOB.
- Context lifecycle:
  - `gaudi2_ctx_init()` / `gaudi2_ctx_fini()`, `gaudi2_internal_cb_pool_init()` / `_fini()`, `gaudi2_map_virtual_msix_doorbell_memory()`.
  - Reprograms MMU for user ASID, restores user-visible register state, allocates/maps an internal host CB pool, and maps a reserved VA for virtual MSI-X doorbells.
- CB helpers:
  - `gaudi2_gen_signal_cb()`, `gaudi2_gen_wait_cb()`, `gaudi2_add_mon_msg_short()`, `gaudi2_add_arm_monitor_pkt()`, `gaudi2_add_fence_pkt()`.
  - These encode Gaudi2 packet formats used by the scheduler/completion path.
- Address translation helpers:
  - `gaudi2_mmu_scramble_addr()` / `gaudi2_mmu_descramble_addr()`.
  - Implement DRAM-page to DMMU-page remapping logic based on `num_functional_hbms`.
- ASIC ops table:
  - `gaudi2_funcs` and `gaudi2_set_asic_funcs()` bind this file into the common driver framework.

**Dependencies**
- Strongly depends on common Habanalabs infrastructure:
  - `struct hl_device`, `struct hl_ctx`, `struct hl_cs`, `hl_poll_timeout`, `hl_fw_*`, `hl_mmu_*`, `hl_notifier_event_send_all`, `hl_capture_engine_err`, `hl_device_cond_reset`, `hl_handle_page_fault`, `hl_handle_razwi`.
- Depends on Gaudi2-specific register/macro tables and enums:
  - `mm*` register defines, `GAUDI2_EVENT_*`, `GAUDI2_QUEUE_ID_*`, engine-id mappings, status-bit macros like `IS_QM_IDLE`, `IS_DMA_IDLE`, `IS_DEC_IDLE`.
- The event logic assumes firmware ABI layouts for EQ payload unions such as `hl_eq_ecc_data`, `hl_eq_hbm_sei_data`, `hl_eq_razwi_with_intr_cause`, `hl_eq_engine_arc_intr_data`.

**Integration role**
- This is the ASIC-specific execution layer for Gaudi2 under the generic Habanalabs driver model.
- `gaudi2_handle_eqe()` is the main runtime fault/event integration point: it translates raw firmware/hardware events into logs, notifier events, engine error capture, and reset decisions.
- `gaudi2_mmu_prepare()` and context init code connect userspace contexts/ASIDs to device engines and reserved host mappings.
- The scrub/memset helpers are bring-up/reset hygiene: they clear SRAM/DRAM using engine-side DMA rather than CPU register pokes.
- The `gaudi2_funcs` table is the ABI surface the rest of the driver uses; unimplemented stubs in this chunk effectively advertise missing features.

**Risks / sharp edges**
- This code is highly register-layout-sensitive; wrong offsets or enabled-mask assumptions can misprogram MMU/QM state across engines.
- Several functions are explicit stubs or placeholders:
  - `gaudi2_context_switch()`, `gaudi2_restore_phase_topology()`, `gaudi2_collective_wait_*()`, monitor/state-dump helpers, `gaudi2_get_sob_addr()`, `gaudi2_get_stream_master_qid_arr()`.
  - The ops table still exposes them, so callers must tolerate no-op / unsupported behavior.
- Memory scrub path is invasive:
  - Temporarily forces EDMA MMU bypass, writes command buffers into DRAM user space, uses a shared SOB completion counter, and toggles QMAN test mode.
  - Failures mid-sequence could leave hardware state partially restored if cleanup assumptions break.
- Event handling mixes “log only”, “notify”, and “reset” policies; correctness depends on `gaudi2_irq_map_table`, firmware version checks, and `is_critical` semantics.
- RAZWI/MMU fault handlers can clear hardware state as part of diagnosis; repeated polling/ack paths must be carefully ordered.
- Some loops/indices are nontrivial due to special-case topology, e.g. TPC6/TPC24, shared PCIe decoders, NIC QM pairing, scrambled HBM mapping.

**Study notes**
- Read this chunk in four passes:
  1. `gaudi2_handle_eqe()` plus its helper families to understand runtime fault taxonomy.
  2. `gaudi2_mmu_prepare()` and `gaudi2_ctx_init()` to understand per-ASID device programming.
  3. `gaudi2_memset_device_memory()` to understand engine-driven scrubbing and SOB-based completion.
  4. `gaudi2_funcs` to see which behaviors the common layer expects from this ASIC backend.
- Pay attention to the distinction between:
  - user-engine vs general-hardware notifier bits,
  - hard-reset escalation vs delayed reset,
  - MMU “real page size” vs DRAM page size vs scrambled DMMU page representation.
- The chunk shows the driver as a thin but very broad hardware orchestration layer: most logic is register programming, firmware ABI decoding, and policy around when to escalate faults.
