## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_vi.c`
- Purpose: VI-family MQD manager for compute, HIQ/DIQ, and SDMA queues; allocates, initializes, updates, checkpoints, restores, and exposes per-type `mqd_manager` vtables.
- Important symbols/configuration: `init_mqd`, `__update_mqd`, `load_mqd`, `update_cu_mask`, `get_wave_state`, `checkpoint_mqd`, `restore_mqd`, `mqd_manager_init_vi`; hardcoded VI defaults such as `header = 0xC0310800`, full-CU masks, `CP_MQD_CONTROL__PRIV_STATE__SHIFT`, AQL `cp_hqd_iq_rptr = 1`, and CWSR fields gated by `mm->dev->kfd->cwsr_enabled`.
- Dependencies: VI-specific struct/register headers (`vi_structs.h`, `gfx_8_0_*`, `oss_3_0_*`), core KFD types from `kfd_priv.h`, external helpers like `kfd_gtt_sa_allocate`, `kfd_free_mqd_cp`, `kfd_load_mqd_sdma`, `kfd_destroy_mqd_*`, `mqd_symmetrically_map_cu_mask`, and `kfd2kgd->hqd_load`.
- Integration role: translates generic `queue_properties` into hardware MQD layout, then installs the correct function table into `struct mqd_manager` for the DQM/HWS path.
- Risks: bitfield programming is register-layout-sensitive; EOP size is manually clamped because HW “does not clamp this field correctly”; restore paths only patch doorbell state and mark queues inactive, so replay correctness depends on surrounding restore flow; VI compute checkpoint intentionally omits copying control stack to userspace.
- Study notes: compare `update_mqd` vs `update_mqd_hiq` vs `update_mqd_sdma`, and note that HIQ/DIQ reuse compute MQD layout with privilege/KMD bits added in `init_mqd_hiq`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager.c`
- Purpose: common packet-manager control plane for building runlist IBs, choosing ASIC-specific PM4 encoders, and submitting scheduler packets on the privileged kernel queue.
- Important symbols/configuration: `pm_calc_rlib_size`, `pm_allocate_runlist_ib`, `pm_create_runlist_ib`, `pm_init`, `pm_send_runlist`, `pm_send_set_resources`, `pm_send_query_status`, `pm_send_unmap_queue`, `pm_config_dequeue_wait_counts`; oversubscription flags cover process count, compute queue count, GWS, and mixed XNACK mode.
- Dependencies: `device_queue_manager` counters and queue lists, `kernel_queue_*` APIs, per-ASIC `packet_manager_funcs` (`kfd_vi_pm_funcs`, `kfd_v9_pm_funcs`, `kfd_aldebaran_pm_funcs`), GTT SA allocation, and ASIC/IP selection macros from `kfd_priv.h`.
- Integration role: serializes HWS/MES command submission behind `pm->lock`; builds a runlist IB from active process/queue state, then emits a `RUN_LIST` packet on HIQ.
- Risks: `inc_wptr` only warns on IB overflow; runlist construction depends on packet size accounting staying exact; XNACK-conflict handling does a two-pass process grouping, so queue ordering is scheduler-visible; `pm->allocated`/`pm_release_ib` lifecycle is shared across debugfs and submission paths.
- Study notes: the generic layer is mostly policy and buffer management; actual packet bit layouts live in the VI/v9 backend files.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_v9.c`
- Purpose: GFX9+/Aldebaran packet encoders for MAP_PROCESS, MAP_QUEUES, RUN_LIST, SET_RESOURCES, UNMAP_QUEUES, QUERY_STATUS, and dequeue-wait-count configuration.
- Important symbols/configuration: `pm_map_process_v9`, `pm_map_process_aldebaran`, `pm_runlist_v9`, `pm_set_resources_v9`, `pm_map_queues_v9`, `pm_config_dequeue_wait_counts_v9`, `pm_unmap_queues_v9`, `pm_query_status_v9`, plus exported `kfd_v9_pm_funcs` and `kfd_aldebaran_pm_funcs`.
- Dependencies: packet layout headers `kfd_pm4_headers_ai.h` and `kfd_pm4_headers_aldebaran.h`, PM4 opcode builder from VI, GC register masks, `build_dequeue_wait_counts_packet_info` callback from `kfd2kgd`, and process/device fields like `watch_points`, debug trap state, `enforce_isolation`, and XNACK chain flags.
- Integration role: backend selected by `pm_init` for SOC15+ devices; converts `qcm_process_device` and `queue` state into exact PM4/MES packet payloads consumed by firmware/HWS.
- Risks: many IP-version-specific branches, especially dequeue wait tuning and extended SDMA engine selection; `process_cnt` is forced to 1 when isolation cleaning is enabled; Aldebaran debug/watchpoint programming assumes the packet/watchpoint array shape matches `num_of_watch_points`.
- Study notes: `pm_map_queues_v9` is the key place where SDMA engine numbering diverges from VI, and `pm_config_dequeue_wait_counts_v9` is the only backend here that emits MMIO `WRITE_DATA`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_packet_manager_vi.c`
- Purpose: VI/CIK PM4 packet builders and shared `pm_build_pm4_header`.
- Important symbols/configuration: `pm_build_pm4_header`, `pm_map_process_vi`, `pm_runlist_vi`, `pm_set_resources_vi`, `pm_map_queues_vi`, `pm_unmap_queues_vi`, `pm_query_status_vi`, `pm_release_mem_vi`, and exported `kfd_vi_pm_funcs`.
- Dependencies: VI packet layout header `kfd_pm4_headers_vi.h`, PM4 opcode constants, and generic KFD queue/process structures.
- Integration role: backend used by `pm_init` for CIK/VI-era ASICs and reused for CIK because the comment states their PM4 packet structures match VI.
- Risks: packet field widths are older and narrower than AI/v9; no dequeue-wait-count support here; `pm_release_mem_vi` emits cache flush + interrupt semantics directly, so its layout must stay firmware-exact.
- Study notes: this file is the simplest reference for packet flow because it lacks later debug/XNACK/per-engine extensions.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers.h`
- Purpose: shared/legacy PM4 header definitions and older MAP_PROCESS layouts.
- Important symbols/configuration: `union PM4_MES_TYPE_3_HEADER`, `struct pm4_map_process`, `struct pm4_map_process_scratch_kv`, and `CACHE_FLUSH_AND_INV_TS_EVENT`.
- Dependencies: standard integer types only; consumed by PM4-encoding code that needs exact packet struct layout.
- Integration role: provides ABI-level C struct overlays for packet words, especially older map-process forms.
- Risks: bitfield packing and naming are hardware-ABI-sensitive; this file defines only a subset of PM4 packets, so callers must pair it with ASIC-specific headers.
- Study notes: compare the older `page_table_base:28`/`bitfields10` layout here with the later AI/VI packet headers to see how MAP_PROCESS evolved.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers_ai.h`
- Purpose: GFX9+/AI PM4/MES packet struct and enum definitions.
- Important symbols/configuration: packet structs for `pm4_mes_set_resources`, `pm4_mes_runlist`, `pm4_mes_map_process`, `PM4_MES_MAP_PROCESS_VM`, `pm4_mes_map_queues`, `pm4_mes_query_status`, `pm4_mes_unmap_queues`, `pm4_mec_release_mem`, and `pm4_mec_write_data_mmio`; enums define queue types, engine selectors, unmap actions, and write-data semantics.
- Dependencies: no code logic; consumed directly by `kfd_packet_manager_v9.c`.
- Integration role: this is the binary contract between KFD software packet encoders and AI-family firmware/HWS parsers.
- Risks: field widths differ materially from VI, including doorbell offsets, extended engine selectors, and XNACK-related fields; any struct drift would silently corrupt packet programming.
- Study notes: `pm4_mec_write_data_mmio` is only relevant because v9 dequeue wait tuning writes MMIO through PM4 rather than CPU-side register writes.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers_aldebaran.h`
- Purpose: Aldebaran-specific extension of MAP_PROCESS packet layout.
- Important symbols/configuration: `struct pm4_mes_map_process_aldebaran` adds `single_memops`, `tmz`, `spi_gdbg_per_vmid_cntl`, `tcp_watch_cntl[4]`, and completion-signal fields around the AI-era base layout.
- Dependencies: relies on the shared `PM4_MES_TYPE_3_HEADER` definition and is consumed by `pm_map_process_aldebaran`.
- Integration role: enables per-debug-VMID/watchpoint programming when building map-process packets for Aldebaran-class hardware.
- Risks: fixed `tcp_watch_cntl[4]` array means software and hardware/device-info watchpoint counts must stay aligned; debug fields directly encode runtime debugger state into scheduler packets.
- Study notes: this file is intentionally narrow; almost all non-MAP_PROCESS packets still reuse the generic v9 definitions.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_headers_vi.h`
- Purpose: VI-era PM4/MES packet struct and enum definitions.
- Important symbols/configuration: `PM4_MES_TYPE_3_HEADER`, `pm4_mes_set_resources`, `pm4_mes_runlist`, `pm4_mes_map_process`, `pm4_mes_map_queues`, `pm4_mes_query_status`, `pm4_mes_unmap_queues`, `pm4_mec_release_mem`, and `CACHE_FLUSH_AND_INV_TS_EVENT`.
- Dependencies: consumed by `kfd_packet_manager_vi.c`.
- Integration role: defines the exact word/bit layout for VI packet encoders and therefore the firmware-facing ABI for those commands.
- Risks: doorbell offsets are narrower than later generations, `ib_base_hi` is split differently, and enum namespaces differ from AI; mixing these layouts with AI builders would be catastrophic.
- Study notes: the VI header is also where the older `RELEASE_MEM` encoding lives, including the `atc` bit used by `pm_release_mem_vi`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_pm4_opcodes.h`
- Purpose: central opcode list for PM4 type-3 packets plus packet-type constants.
- Important symbols/configuration: `enum it_opcode_type` includes scheduler opcodes `IT_SET_RESOURCES`, `IT_MAP_PROCESS`, `IT_MAP_QUEUES`, `IT_UNMAP_QUEUES`, `IT_QUERY_STATUS`, `IT_RUN_LIST`, plus generic compute opcodes; `PM4_TYPE_0/2/3`.
- Dependencies: used by `pm_build_pm4_header` and all packet encoders.
- Integration role: keeps packet builders readable and consistent across VI and v9 backends.
- Risks: these constants are hardware ABI, not ordinary software enums; incorrect values would still compile but emit invalid packets.
- Study notes: the scheduler-specific opcodes are clustered at `0xA0`-`0xA5`, which makes the control-plane command set easy to spot.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_priv.h`
- Purpose: main internal KFD contract header; defines device/process/queue data structures, module-parameter knobs, cross-module helpers, CRIU structs, and packet/MQD manager interfaces.
- Important symbols/configuration: `KFD_GC_VERSION`, `KFD_SUPPORT_XNACK_PER_PROCESS`, `KFD_UNMAP_LATENCY_MS`, `QUEUE_IS_ACTIVE`, `struct queue_properties`, `struct queue`, `struct qcm_process_device`, `struct kfd_process_device`, `struct kfd_process`, `struct packet_manager`, `struct packet_manager_funcs`, `struct scheduling_resources`, `enum kfd_unmap_queues_filter`, `enum kfd_queue_type`, `enum kfd_config_dequeue_wait_counts_cmd`.
- Dependencies: broad Linux, DRM, AMDGPU, MMU notifier, and KFD/AMDGPU shared interfaces.
- Integration role: nearly every file in this subset includes it; it is the shared schema for DQM/PQM/process management, packet emission, queue memory validation, CWSR, debug, and CRIU.
- Risks: very high coupling; many exposed globals/module params alter behavior at runtime; CRIU structs and packet-manager vtables act like internal ABI and must stay in sync with userspace/kernel restore code.
- Study notes: for this subset, start with `queue_properties`, `qcm_process_device`, `packet_manager_funcs`, and the function declarations around PQM/PM/MQD managers.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_process.c`
- Purpose: lifecycle manager for `struct kfd_process`: creation, MMU-notifier registration, sysfs/procfs exposure, per-device VM binding, CWSR/IB setup, queue eviction/restore, XNACK mode selection, interrupt draining, and exception delivery.
- Important symbols/configuration: `kfd_create_process`, `create_process`, `kfd_process_notifier_release_internal`, `kfd_process_device_init_vm`, `kfd_process_evict_queues`, `kfd_process_restore_queues`, `kfd_process_xnack_mode`, `kfd_reserved_mem_mmap`, `kfd_process_drain_interrupts`, plus sysfs/procfs helpers and restore/evict workers.
- Dependencies: MMU notifier/SRCU/workqueues, AMDGPU GPUVM alloc/map/sync helpers, PQM/DQM operations, SVM, debug trap support, reset workqueues, runtime PM, and sysfs/kobject APIs.
- Integration role: owns the per-mm KFD object that ties process address space, per-device state, queue management, eviction fences, and debugger/runtime state together.
- Risks: teardown is concurrency-heavy and ordered around MMU notifier callbacks, SRCU lookups, workqueues, and GPU reset; `kfd_process_free_id` looks inconsistent with `kfd_process_alloc_id` because it only frees when `context_id == KFD_CONTEXT_ID_PRIMARY`; `kfd_procfs_show` returns `0` for `"pasid"` in the visible code, which is worth verifying.
- Study notes: the most relevant flows here are `create_process` -> `kfd_process_device_init_vm` -> queue creation, and MMU notifier release -> dequeue -> PQM teardown -> deferred object free.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_process_queue_manager.c`
- Purpose: per-process queue registry and orchestration layer on top of DQM; allocates queue IDs, creates/destroys queues, updates MQDs/properties, handles GWS assignment, and implements CRIU queue checkpoint/restore.
- Important symbols/configuration: `pqm_init`, `pqm_create_queue`, `pqm_destroy_queue`, `pqm_update_queue_properties`, `pqm_update_mqd`, `pqm_set_gws`, `kfd_process_dequeue_from_device`, `kfd_process_get_queue_info`, `kfd_criu_checkpoint_queues`, `kfd_criu_restore_queue`, `pqm_get_queue_checkpoint_info`.
- Dependencies: DQM ops, `queue` helpers, procfs helpers, AMDGPU reset/MES kernel-memory helpers, GWS process-binding helpers, CRIU private structs, and topology/IP-version checks.
- Integration role: translates process-level queue requests into device-level DQM actions while tracking queue IDs and process/device bookkeeping.
- Risks: queue-count limits vary by ASIC/debug mode (`127`, `255`, or half HQDs); queue creation and restore trust serialized MQD/control-stack sizes; GFX10+ CU masks are validated pairwise for WGP hardware; unregister/dequeue ordering is stateful and easy to break.
- Study notes: `pqm_create_queue` is the hub for normal queue bring-up, while the CRIU helpers define the serialized layout as `priv_data + mqd blob + ctl_stack blob`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_queue.c`
- Purpose: low-level queue object and buffer management, plus computed sizing for context-save/restore, debug memory, and EOP buffers.
- Important symbols/configuration: `init_queue`, `uninit_queue`, `kfd_queue_buffer_get`, `kfd_queue_acquire_buffers`, `kfd_queue_release_buffers`, `kfd_queue_unref_bo_vas`, `kfd_queue_ctx_save_restore_size`, and the gfx-version-dependent sizing helpers/macros for SGPR/VGPR/HWREG/LDS/context-save layout.
- Dependencies: topology properties, AMDGPU VM/BO lookup and reservation APIs, optional SVM path for CWSR backing, and queue/process-device structs from `kfd_priv.h`.
- Integration role: validates that userspace-provided queue pointers and backing BOs match exact GPU mappings, then computes the per-device resource sizes that queue creation and CRIU rely on.
- Risks: strict page-aligned size matching can reject partially valid mappings; GFX7/GFX8 AQL queues use a special “appears twice actual size” rule; CWSR fallback to SVM is only for the context-save area; sizing logic contains many hardcoded gfx-version constants and formulas.
- Study notes: `kfd_queue_ctx_save_restore_size` is the sizing source of truth for `ctl_stack_size`, `debug_memory_size`, `cwsr_size`, and `eop_buffer_size`, so it is worth reading before the queue-creation and restore paths.
