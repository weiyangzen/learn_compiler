## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v10.c`
- Purpose: GFX10-specific KFD interrupt classifier/worker for CP, SQ, SDMA, VM fault, and fence events. It exports `event_interrupt_class_v10`.
- Important symbols: SQ interrupt bitfield enums/macros, debug trap extractors (`KFD_DEBUG_DOORBELL_ID`, `KFD_DEBUG_TRAP_CODE`, `KFD_DEBUG_CP_BAD_OP_ECODE`), `event_interrupt_isr_v10`, `event_interrupt_wq_v10`.
- Dependencies: relies on IH-entry decode macros from `soc15_int.h`, event/debug helpers from `kfd_events.h`/`kfd_debug.h`, and queue-manager state on `kfd_node`.
- Integration role: ISR stage filters only KFD-relevant VMIDs/clients/sources and queues interesting entries; WQ stage converts them into KFD event signals, debugger notifications, VM-fault exceptions, or process-close fence draining.
- Risks: VM-fault path populates `prot_valid/read/write` but never sets `info.prot_exec`, so `NoExecute` is effectively always clear here; client/source allowlists are hard-coded and easy to drift as hardware IDs evolve.
- Study notes: GFX10 SQ encoding moved to `{context_id1[7:6], context_id0[...]}` and uses 23-bit signal payloads; poison-consumption handling is not present yet, unlike later generations.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v11.c`
- Purpose: GFX11 interrupt processing with added poison-consumption/RAS handling and slightly different SQ packet layouts. Exports `event_interrupt_class_v11`.
- Important symbols: `print_sq_intr_info_*`, `event_interrupt_poison_consumption_v11`, `KFD_CTXID0_*` extractors, `SOC21_*` client/source IDs.
- Dependencies: adds `kfd_smi_events.h`, VMC fault source definitions, and RAS/reset hooks such as `amdgpu_amdkfd_ras_poison_consumption_handler`.
- Integration role: combines debugger event generation, SMI VM-fault notifications, queue reset attempts on poison consumption, and normal event signaling from the common KFD interrupt workqueue.
- Risks: `print_sq_intr_info_error` extracts `SIMD_ID`/`WGP_ID` from `context_id0` using `...CTXID1` fields, which looks like a logging-only decode bug; VM-fault exception data again never derives `prot_exec`, so execute faults are not surfaced through `NoExecute`.
- Study notes: ISR rejects MES fence `CP_END_OF_PIPE` packets via `AMDGPU_FENCE_MES_QUEUE_FLAG`; SQ error interrupts now trigger poison flow for non-illegal-inst/non-memviolation error types.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v12_1.c`
- Purpose: GFX12.1 interrupt handler variant with node-aware filtering and newer poison-consumption flow. Exports `event_interrupt_class_v12_1`.
- Important symbols: `kfd_irq_is_from_node`, `event_interrupt_poison_consumption_v12_1`, `RAS_EVENT_LOG`, `amdgpu_amdkfd_ras_pasid_poison_consumption_handler`.
- Dependencies: extends the v11-style logic with `amdgpu_ras_mgr.h` and node/XCC-aware routing via IH `NODEID`.
- Integration role: ensures interrupts belong to this node before KFD processing, then routes CP/SDMA/SQ/VM-fault/fence events into debugger, SMI, poison, or event-signaling paths.
- Risks: same likely logging decode issue in `print_sq_intr_info_error` (`context_id0` used with `...CTXID1` fields); CP end-of-pipe uses `kfd_signal_event_interrupt(..., false)` while older files pass `true`, so semantics differ and deserve cross-checking.
- Study notes: unlike v11, VM-fault clients are explicitly `VMC` and `UTCL2` only; PASID absence is escalated with `WARN_ONCE`, making missing PASID an explicit bug condition.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_int_process_v9.c`
- Purpose: GFX9 interrupt processing, including legacy PASID patch-up for no-HWS scheduling and multi-XCC variants for 9.4.3/9.4.4/9.5.0.
- Important symbols: `KFD_CONTEXT_ID_GET_SQ_INT_DATA`, `context_id_expected`, `event_interrupt_poison_consumption_v9`, `event_interrupt_isr_v9_4_3`, `event_interrupt_class_v9[_4_3]`.
- Dependencies: pulls in SMI and RAS support, scheduler policy from DQM, firmware/IP version checks, and node routing helpers.
- Integration role: bridges raw IH entries into KFD event/debug/fault/poison actions while compensating for older firmware quirks such as missing PASID and bogus zero `context_id`.
- Risks: heavy generation/firmware branching increases maintenance risk; PASID patching mutates copied IH entries based on `vmid_pasid`, so scheduler state must stay exact; VM-fault `NoExecute` has the same unset-`prot_exec` issue.
- Study notes: GFX9 SQ payload is reconstructed across `context_id0/1`, unlike later flat layouts; poison handling is broader here and picks reset mode based on IP version and PMFW version.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_interrupt.c`
- Purpose: common interrupt buffering/workqueue layer for KFD. It decouples ISR-time filtering from slower processing.
- Important symbols: `KFD_IH_NUM_ENTRIES`, `kfd_interrupt_init/exit`, `enqueue_ih_ring_entry`, `interrupt_wq`, `interrupt_is_wanted`.
- Dependencies: uses per-node `ih_fifo`, per-device `event_interrupt_class`, kernel `kfifo`, workqueues, and memory barriers.
- Integration role: every ASIC-specific `event_interrupt_class` plugs into this file; ISR-side code asks `interrupt_is_wanted`, queues entries, then `interrupt_wq` drains them through the generation-specific `interrupt_wq` callback.
- Risks: fixed FIFO with no back-pressure can drop interrupts under load; code assumes single reader/writer and non-reentrancy around FIFO helpers.
- Study notes: `interrupt_is_wanted` intentionally avoids boolean short-circuiting so all client ISR hooks could contribute if the design ever expands beyond one class.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_kernel_queue.c`
- Purpose: allocates, initializes, submits to, and destroys kernel-managed queues such as HIQ.
- Important symbols: `kq_initialize`, `kq_uninitialize`, `kq_acquire_packet_buffer`, `kq_submit_packet`, `kernel_queue_init/uninit`.
- Dependencies: queue setup via `init_queue`, MQD managers from DQM, doorbell allocators, GTT SA memory allocators, PM4 packet constants, and GPU reset/FED checks.
- Integration role: provides the low-level ring buffer and doorbell plumbing KFD uses for internal command submission, especially HIQ management.
- Risks: wraparound logic reserves one dword permanently and fills tail with NOPs, so callers must size packets carefully; `kq_uninitialize` skips HIQ destroy if `down_read_trylock` fails during reset-domain contention, which may leave hardware state to broader reset flows.
- Study notes: write-pointer handling supports 32-bit and 64-bit doorbells; submission aborts on `amdgpu_amdkfd_is_fed`, treating fatal error detect as a hard stop.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_kernel_queue.h`
- Purpose: declares the kernel queue API and the `struct kernel_queue` layout.
- Important symbols: `kq_acquire_packet_buffer`, `kq_submit_packet`, `kq_rollback_packet`, fields for queue memory objects, pending write pointers, and fence storage.
- Dependencies: depends on `kfd_priv.h` types, `mqd_manager`, `queue`, and `kfd_mem_obj`.
- Integration role: shared contract for internal queue users and the implementation in `kfd_kernel_queue.c`.
- Risks: ownership/lifetime is manual; the union of `wptr64_kernel` and `wptr_kernel` means callers must respect `doorbell_size`.
- Study notes: comments document the acquire/submit/rollback protocol; `fence_mem_obj`/`fence_*` fields exist here but are not exercised in the visible implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_migrate.c`
- Purpose: HMM/SVM migration engine for moving pages between system RAM and GPU VRAM, including CPU-fault-driven migration back to RAM.
- Important symbols: `svm_migrate_copy_memory_gart`, `svm_migrate_vma_to_vram`, `svm_migrate_vma_to_ram`, `svm_migrate_vram_to_ram`, `svm_migrate_to_vram`, `svm_migrate_to_ram`, `kgd2kfd_init_zone_device`.
- Dependencies: tightly coupled to amdgpu VM/TTM/GART/job APIs, Linux `migrate_vma`, HMM `dev_pagemap`, KFD SVM range tracking, and SMI migration event hooks.
- Integration role: backs KFD shared virtual memory by allocating device-private/coherent page structs, copying data with SDMA/GART mappings, and updating process/range accounting.
- Risks: many partial-migration/error paths with mixed CPU/VRAM pages are easy to get wrong; migration is serialized on shared move entities and can become a bottleneck; CPU-fault path depends on `zone_device_data` and process/mm lifetimes remaining valid.
- Study notes: VRAM-to-VRAM migration is implemented as VRAM->RAM then RAM->VRAM fallback; `kgd2kfd_init_zone_device` only enables HMM on GFX9+ and disables support if `devm_memremap_pages` fails.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_migrate.h`
- Purpose: public declarations for SVM migration support when `CONFIG_HSA_AMD_SVM` is enabled.
- Important symbols: `enum MIGRATION_COPY_DIR`, `svm_migrate_to_vram`, `svm_migrate_vram_to_ram`, `svm_migrate_addr_to_pfn`.
- Dependencies: guarded by `CONFIG_HSA_AMD_SVM`; imports MM and KFD/SVM types.
- Integration role: exposes the migration entry points used by the rest of KFD SVM code and fault handlers.
- Risks: no stub declarations for disabled builds beyond the preprocessor guard, so callers must also be conditionally compiled.
- Study notes: minimal header; most policy and complexity live entirely in `kfd_migrate.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_module.c`
- Purpose: top-level KFD module init/exit sequencing, exposed through `kgd2kfd_init/exit`.
- Important symbols: `kfd_init`, `kfd_exit`, parameter validation on `sched_policy` and `max_num_of_queues_per_device`.
- Dependencies: chardev, topology, process workqueue, procfs, and debugfs initialization helpers.
- Integration role: bootstraps KFD subsystems in a fixed order and tears them down in reverse-ish order.
- Risks: procfs init failure is ignored intentionally, so operational visibility may silently degrade; this file assumes external module params are already defined and sane.
- Study notes: there is no `module_init`/`module_exit` here; this is the bridge entry from amdgpu/KGD into KFD.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager.c`
- Purpose: common MQD-manager helpers shared across ASIC-specific MQD implementations.
- Important symbols: `pipe_priority_map`, `allocate_hiq_mqd`, `allocate_sdma_mqd`, `mqd_symmetrically_map_cu_mask`, `kfd_hiq_load_mqd_kiq`, `kfd_destroy_mqd_cp`, `kfd_load_mqd_sdma`, `kfd_mqd_stride`.
- Dependencies: generic KFD/AMDGPU queue-management interfaces and CU topology data from `adev->gfx`.
- Integration role: provides reusable allocation, occupancy, load/destroy wrappers, CU-mask mapping, and stride calculation used by per-generation MQD managers.
- Risks: `mqd_symmetrically_map_cu_mask` is topology-sensitive and full of generation-specific assumptions; incorrect `cu_mask_count` or topology bounds can silently yield hung queues.
- Study notes: `kfd_mqd_stride` aligns MQDs on GFX11+; HIQ/SDMA MQDs are suballocated from a shared `hiq_sdma_mqd` region rather than independently allocated.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager.h`
- Purpose: defines the `mqd_manager` vtable, supporting structs, and shared prototypes/constants.
- Important symbols: `struct mqd_manager`, `struct mqd_user_context_save_area_header`, `KFD_MAX_NUM_SE`, `KFD_MAX_NUM_SH_PER_SE`.
- Dependencies: core KFD types from `kfd_priv.h`; optional `debugfs_show_mqd`.
- Integration role: base ABI between device queue management code and ASIC-specific MQD implementations.
- Risks: wide callback surface means partially populated managers are easy to misuse; several callbacks are optional and must be null-checked by callers.
- Study notes: header distinguishes checkpoint/restore, wave-state extraction, occupancy, and preemption-failure detection as separate concerns rather than one monolithic MQD API.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_cik.c`
- Purpose: CIK-era MQD manager implementation for CP/HIQ/DIQ/SDMA queues.
- Important symbols: `mqd_manager_init_cik`, `init_mqd[_hiq|_sdma]`, `update_mqd[_hiq|_sdma]`, `load_mqd`, `restore_mqd`, `checkpoint_mqd`.
- Dependencies: CIK register/structure headers and generic MQD helper functions.
- Integration role: fills the `mqd_manager` vtable for older hardware generations, including queue state encoding into `struct cik_mqd` and SDMA register shadows.
- Risks: many fields are programmed with magic constants and bit shifts; CIK-specific assumptions like 4-SE arrays and no EOP memory on Mullins-era chips are embedded directly.
- Study notes: HIQ uses the same MQD format as user queues but toggles `PRIV_STATE`/`KMD_QUEUE`; AQL queues enable `cp_hqd_iq_rptr = AQL_ENABLE`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v10.c`
- Purpose: GFX10 MQD manager implementation for compute and SDMA queues.
- Important symbols: `mqd_manager_init_v10`, `init_mqd`, `update_mqd`, `destroy_hiq_mqd`, `get_wave_state`, `update_mqd_sdma`.
- Dependencies: GFX10 register masks/offsets, AMDKFD KGD callbacks, shared MQD helpers.
- Integration role: translates queue properties into `v10_compute_mqd`/`v10_sdma_mqd` layout, including CWSR save-area programming and AQL-specific doorbell/rptr semantics.
- Risks: hardware limits are encoded manually, especially EOP sizing; HIQ destroy depends on doorbell offset extracted from MQD state, so stale MQDs would mis-unmap.
- Study notes: `get_wave_state` only returns header metadata because control stack lives in the user-visible context save area on GFX10; HIQ load uses `hiq_mqd_load` via KIQ instead of plain `hqd_load`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v11.c`
- Purpose: GFX11 MQD manager with expanded SE masks, debug workaround toggles, and MES-aware SDMA allocation behavior.
- Important symbols: `update_cu_mask` with `UPDATE_FLAG_DBG_WA_*`, `mqd_manager_init_v11`, `init_mqd`, `update_mqd_sdma`, `get_wave_state`.
- Dependencies: GFX11 register definitions, atomics-capability query (`amdgpu_amdkfd_have_atomics_support`), MES shared-resource flag.
- Integration role: programs GFX11 compute/SDMA MQDs and exposes them through the common `mqd_manager` interface used by queue management.
- Risks: debug workaround path overwrites all CU masks with coarse `0xffff/0xffffffff` values; SDMA MQD allocation path switches allocator/free functions when MES is enabled, so caller assumptions about backing memory type matter.
- Study notes: GFX11 sets `cp_hqd_hq_status0` bit 29 when PCIe atomics are supported; SDMA polling adds `F32_WPTR_POLL_ENABLE`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12.c`
- Purpose: GFX12 MQD manager, structurally similar to v11 but with updated register names and user-context-save header format.
- Important symbols: `mqd_manager_init_v12`, `init_mqd`, `update_mqd`, `get_wave_state`, `update_mqd_sdma`.
- Dependencies: GFX12 masks, generic AMDKFD queue callbacks, shared stride/alignment helpers.
- Integration role: configures compute/HIQ/DIQ/SDMA queue descriptors for GFX12 hardware and feeds queue state back to debugger/checkpoint paths.
- Risks: no checkpoint/restore callbacks are provided for compute/SDMA here, unlike several earlier generations; consumers must not assume they exist.
- Study notes: `get_wave_state` now writes `struct mqd_user_context_save_area_header` directly rather than the older nested `kfd_context_save_area_header.wave_state` shape.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v12_1.c`
- Purpose: GFX12.1 MQD manager with multi-XCC compute MQDs, metadata queue support, and custom CU-mask mapping.
- Important symbols: `mqd_symmetrically_map_cu_mask_v12_1`, `init_mqd_v12_1`, `update_mqd_v12_1`, `load_mqd_v12_1`, `destroy_mqd_v12_1`, `get_wave_state_v12_1`.
- Dependencies: GFX12.1 masks, DQM state (`current_logical_xcc_start`), XCC iteration macros, and generic queue callbacks.
- Integration role: emits one compute MQD per XCC for compute queues, manages per-XCC CWSR base addresses, and loads/destroys them across all physical instances.
- Risks: pointer arithmetic on `void *` for per-XCC MQD walking is compiler-extension-dependent but common in kernel C; `check_preemption_failed` is stubbed to `false`, so HIQ preemption diagnostics are weaker than older generations.
- Study notes: metadata queue enablement is gated by `metadata_queue_size == queue_size * 4`; PM4 queues target a specific XCC via `pm4_target_xcc_in_xcp`, while AQL queues distribute work with `compute_tg_chunk_size`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`
- Purpose: GFX9 MQD manager, including special handling for CWSR layout bugs and multi-XCC 9.4.3/9.4.4/9.5.0 devices.
- Important symbols: `mqd_stride_v9`, `mqd_on_vram`, `allocate_mqd`, `init_mqd_v9_4_3`, `update_mqd_v9_4_3`, `hiq_load_mqd_kiq_v9_4_3`, `get_wave_state[_v9_4_3]`.
- Dependencies: GFX9/SDMA register masks, DQM XCC state, SR-IOV mode checks, AMDKFD kernel-memory allocation, and HDP flushes.
- Integration role: backs compute/HIQ/DIQ/SDMA queue creation for GFX9, including multi-XCC replication, CWSR control-stack co-location, checkpoint/restore, and per-XCC HIQ handling.
- Risks: this is one of the most complex MQD managers due to hardware bugs, VRAM-vs-GTT allocation choices, multi-XCC fanout, and SR-IOV doorbell mode; state divergence across XCC copies is an obvious failure mode.
- Study notes: when CWSR is enabled for compute queues, MQD allocation may include control stack immediately after the MQD page; for 9.4.3-family parts, both compute and HIQ queues are replicated per XCC and flushed through HDP when stored in VRAM.
