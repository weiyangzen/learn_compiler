## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd.h`
- Purpose: central private interface between `amdgpu` and `amdkfd`, defining shared structs, enums, macros, and the full cross-module API surface.
- Important symbols/configuration: `kgd_mem`, `kfd_mem_attachment`, `amdgpu_amdkfd_fence`, `amdgpu_kfd_dev`, `amdkfd_process_info`, `kgd_engine_type`, `read_user_wptr`, `drm_priv_to_vm`, `KFD_XCP_MEM_ID`, plus many GPUVM/memory/reset/scheduler/RAS/CRIU entry points.
- Dependencies/integration: pulls in DRM, MM, HMM, VM, sync, XCP, topology, and `kgd_kfd_interface.h`; `CONFIG_HSA_AMD`, `CONFIG_HSA_AMD_SVM`, and `CONFIG_DEBUG_FS` gate real implementations vs inline stubs.
- Risks/study notes: this header is effectively the internal contract boundary; many stubs return success-like values when HSA is disabled, so call sites must be config-aware; `read_user_wptr` exists specifically to avoid lock/page-fault cycles and is critical to understand before tracing queue load paths.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`
- Purpose: Aldebaran-specific `kfd2kgd_calls` wiring, mainly around debug-trap control and address-watch programming.
- Important symbols/configuration: `kgd_aldebaran_enable_debug_trap`, `kgd_aldebaran_disable_debug_trap`, `kgd_aldebaran_validate_trap_override_request`, `kgd_aldebaran_set_wave_launch_trap_override`, `kgd_aldebaran_set_wave_launch_mode`, `kgd_gfx_aldebaran_set_address_watch`, and `aldebaran_kfd2kgd`.
- Dependencies/integration: reuses generic GFX9 helpers and Arcturus SDMA helpers; depends on `gc_9_4_2_*` register definitions and `KFD_DBG_TRAP_*` ioctl mask values.
- Risks/study notes: most trap helpers only build register images rather than performing locking/MMIO; watch mask uses `>> 6` here, unlike later 9.4.3 code; `restore_dbg_registers` and `keep_trap_enabled` are explicitly ignored.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.h`
- Purpose: tiny declaration header for Aldebaran-specific debug helpers.
- Important symbols/configuration: exports `kgd_aldebaran_enable_debug_trap` and `kgd_aldebaran_set_wave_launch_mode`.
- Dependencies/integration: consumed by other ASIC backends, notably the 9.4.3 variant, to reuse Aldebaran trap behavior.
- Risks/study notes: no visible include guard or type includes in the snippet, so it relies on inclusion order and prior visibility of `struct amdgpu_device`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`
- Purpose: Arcturus-specific backend pieces, especially SDMA HQD handling and debug-trap behavior that temporarily changes barrier semantics.
- Important symbols/configuration: `get_sdma_rlc_reg_offset`, `kgd_arcturus_hqd_sdma_load/dump/is_occupied/destroy`, `suspend_resume_compute_scheduler`, `set_barrier_auto_waitcnt`, `kgd_arcturus_enable_debug_trap`, `kgd_arcturus_disable_debug_trap`, and `arcturus_kfd2kgd`.
- Dependencies/integration: combines GFX9 shared compute helpers with Arcturus SDMA register layouts; coordinates with DRM scheduler, fence draining, KFD suspend/resume, and `SQ_CONFIG.DISABLE_BARRIER_WAITCNT`.
- Risks/study notes: debug enable/disable is invasive, taking `reset_domain->sem`, suspending KFD, stopping schedulers, waiting for idle, then mutating global SQ behavior; all SDMA ops use timeout polling and depend on `read_user_wptr` fallback behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.h`
- Purpose: declaration header for Arcturus SDMA queue operations.
- Important symbols/configuration: prototypes for `kgd_arcturus_hqd_sdma_load`, `...dump`, `...is_occupied`, `...destroy`.
- Dependencies/integration: lets other backends, including Aldebaran, reuse the Arcturus SDMA implementation.
- Risks/study notes: like the other small headers here, it has no visible guard/include context and assumes kernel types are already in scope.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_fence.c`
- Purpose: implements `dma_fence` subclassing for KFD BO eviction and SVM eviction coordination.
- Important symbols/configuration: `amdgpu_amdkfd_fence_create`, `to_amdgpu_amdkfd_fence`, `amdkfd_fence_enable_signaling`, `amdkfd_fence_release`, `amdkfd_fence_check_mm`, `amdkfd_fence_ops`, and global `fence_seq`.
- Dependencies/integration: ties TTM/AMDGPU eviction to either `kgd2kfd_schedule_evict_and_restore_process` or `svm_range_schedule_evict_svm_bo`; stores `mm_struct` references and per-process `context_id`.
- Risks/study notes: fence meaning depends on `svm_bo == NULL` vs non-NULL; eviction-prevention only applies to non-SVM fences from the same `mm`; the release comment mentions unconditional signaling, but the visible implementation only drops the `mm` ref and frees via RCU.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`
- Purpose: GFX9.4.3-specific backend for multi-XCC hardware, with custom PASID/VMID mapping, HQD load, SDMA ops, and richer trap-mask translation.
- Important symbols/configuration: `kgd_gfx_v9_4_3_hqd_sdma_*`, `kgd_gfx_v9_4_3_set_pasid_vmid_mapping`, `kgd_gfx_v9_4_3_hqd_load`, trap mask `sw<->hw` mappers, `kgd_gfx_v9_4_3_set_address_watch`, `kgd_gfx_v9_4_3_hqd_sdma_get_doorbell`, and `gc_9_4_3_kfd2kgd`.
- Dependencies/integration: uses `GET_INST`, `WREG32_XCC`, ATHUB, OSSSYS LUT programming, and reuses Aldebaran trap enable/launch-mode plus many GFX9 shared helpers.
- Risks/study notes: AID/XCC LUT programming is subtle and stateful because `IH_VMID_LUT_INDEX` is saved/restored; compute HQD load still relies on guessed 64-bit WPTR reconstruction; `clear_address_watch` is a no-op stub returning `0`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10.c`
- Purpose: main GFX10 KFD backend covering queue programming, SDMA queue management, VMID/PASID mapping, debug traps, address watch, and trap-handler setup.
- Important symbols/configuration: SRBM helpers, `kgd_program_sh_mem_settings`, `kgd_set_pasid_vmid_mapping`, `kgd_hqd_load`, `kgd_hiq_mqd_load`, `kgd_hqd_sdma_*`, `kgd_hqd_destroy`, `kgd_gfx_v10_*debug*`, `kgd_gfx_v10_set_address_watch`, `program_trap_handler_settings`, and `gfx_v10_kfd2kgd`.
- Dependencies/integration: depends on `nv_grbm_select`, KIQ packet programming, GFX hub VM setup, ATHUB/OSSSYS register maps, and shared KFD debug-trap ioctl masks.
- Risks/study notes: PASID mapping completion wait is compiled out with `#if 0`; several callback slots are visible stubs (`hqd_get_pq_addr`, `hqd_reset`, `hqd_sdma_get_doorbell`); debug-trap override is intentionally restricted to address-watch because the trap mask is global, not per-process.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10.h`
- Purpose: declaration header for exported GFX10 debug/watch/wait-count/reset helpers.
- Important symbols/configuration: prototypes for debug trap enable/disable/override, wave launch mode, address-watch set/clear, wait-count helpers, and HQD reset/query helpers.
- Dependencies/integration: reused by both `gfx_v10.c` and `gfx_v10_3.c` to share non-ASIC-specific debug functionality.
- Risks/study notes: this header exposes only the shared/debug subset, not the full queue-load path; no visible include guard in the snippet.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`
- Purpose: GFX10.3 variant backend with its own queue/SDMA register plumbing, VMID/PASID setup, and trap-handler programming while reusing GFX10 debug helpers.
- Important symbols/configuration: `set_pasid_vmid_mapping_v10_3`, `hqd_load_v10_3`, `hiq_mqd_load_v10_3`, `hqd_sdma_*_v10_3`, `hqd_destroy_v10_3`, `wave_control_execute_v10_3`, `program_trap_handler_settings_v10_3`, and `gfx_v10_3_kfd2kgd`.
- Dependencies/integration: uses `nv_grbm_select`, `v10_structs`, `OSSSYS`/`ATHUB` 2.1.0 register maps, KIQ queue mapping packets, and shared `kgd_gfx_v10_*` debug/address-watch helpers.
- Risks/study notes: comment says ATC is defeatured, yet `get_atc_vmid_pasid_mapping_info_v10_3` still reads ATC mapping state; PT-base setup lacks the visible VMID validity check present in v10/v9; queue WPTR logic retains the same “assume no overflow” heuristic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v11.c`
- Purpose: GFX11 backend with soc21 register selection, updated SDMA queue register layout, and per-VMID trap-control image builders.
- Important symbols/configuration: `program_sh_mem_settings_v11`, `set_pasid_vmid_mapping_v11`, `hqd_load_v11`, `hiq_mqd_load_v11`, `hqd_sdma_*_v11`, `hqd_destroy_v11`, `kgd_gfx_v11_*debug*`, trap-mask conversion helpers, `kgd_gfx_v11_set_address_watch`, and `gfx_v11_kfd2kgd`.
- Dependencies/integration: uses `soc21_grbm_select`, GFX11 register names (`reg*`), KIQ mapping packets, and shared VM setup via `gfxhub.funcs->setup_vm_pt_regs`.
- Risks/study notes: `get_atc_vmid_pasid_mapping_info` is explicitly `NULL`; multiple helpers remain stubbed (`clear_address_watch`, `hqd_get_pq_addr`, `hqd_reset`, `hqd_sdma_get_doorbell`); wave-start/end trap support is conditioned on `amdgpu_ip_version(...) >= 11.0.4`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12.c`
- Purpose: partial GFX12 backend focused on interrupts, dump paths, wave control, debug traps, and address-watch setup.
- Important symbols/configuration: `init_interrupts_v12`, `hqd_dump_v12`, `hqd_sdma_dump_v12`, `wave_control_execute_v12`, `kgd_gfx_v12_*debug*`, trap mask conversion helpers, `kgd_gfx_v12_set_wave_launch_mode`, `kgd_gfx_v12_set_address_watch`, and `gfx_v12_kfd2kgd`.
- Dependencies/integration: uses `soc24_grbm_select`, GFX12 register maps, and KFD debug ioctl trap masks; callback table is much smaller than earlier generations.
- Risks/study notes: visible implementation is incomplete for a full KFD backend, with no compute HQD load/destroy path here and stubs for clear-watch and SDMA doorbell query; wave launch mode specially treats mode `4` as `STALL_VMID`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v12_1.c`
- Purpose: GFX12.1/XCC-aware follow-on backend for dump, wave control, debug traps, and address-watch programming.
- Important symbols/configuration: instance-aware SRBM helpers, `init_interrupts_v12_1`, `get_sdma_rlc_reg_offset` using `num_inst_per_xcc`, `hqd_dump_v12_1`, `hqd_sdma_dump_v12_1`, `wave_control_execute_v12_1`, `kgd_gfx_v12_1_*debug*`, `kgd_gfx_v12_1_set_address_watch`, and `gfx_v12_1_kfd2kgd`.
- Dependencies/integration: uses `amdgpu_gfx_select_me_pipe_q`, `GET_INST`, per-XCC SDMA instance math, and GFX12.1 register definitions.
- Risks/study notes: still partial like `gfx_v12.c`; raw `kmalloc(HQD_N_REGS*2*sizeof(uint32_t))` is used instead of `kmalloc_objs`; watch-address high bits expand to `0x1ffffff`, which is a visible ABI/register-layout difference from v12’s 16-bit high field mask.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v7.c`
- Purpose: legacy CIK/GFX7 KFD backend for SH memory, queue load/dump/destroy, SDMA queue control, VMID/PASID mapping, scratch backing, and VM fault support.
- Important symbols/configuration: SRBM helpers, `kgd_program_sh_mem_settings`, `kgd_set_pasid_vmid_mapping`, `kgd_hqd_load`, `kgd_hqd_sdma_load`, `kgd_hqd_destroy`, `kgd_wave_control_execute`, `set_scratch_backing_va`, `set_vm_context_page_table_base`, `read_vmid_from_vmfault_reg`, and `gfx_v7_kfd2kgd`.
- Dependencies/integration: relies on raw CIK/GMC/OSS register headers and `cik_mqd` / `cik_sdma_rlc_registers`; `read_user_wptr` is used with an explicit drop/reacquire of `srbm_mutex` to avoid lock inversion.
- Risks/study notes: dequeue destroy uses busy waiting with IRQs disabled and preemption off; page-table programming only writes the low 32-bit VM base register visible here; `kgd_hqd_sdma_get_doorbell` is an unimplemented stub.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v8.c`
- Purpose: VI/GFX8 backend, structurally similar to GFX7 but with HIQ scheduler programming and Tonga-specific EOP handling.
- Important symbols/configuration: `kgd_hqd_load` programs HIQ via `RLC_CP_SCHEDULERS` when `vmid == 0`, preserves Tonga EOP registers, provides SDMA load/dump/destroy, and exports `gfx_v8_kfd2kgd`.
- Dependencies/integration: uses VI-era structs (`vi_mqd`, `vi_sdma_mqd`) and raw register headers; integrates with KFD via the same queue-load / doorbell / preemption patterns as older hardware.
- Risks/study notes: same lock-drop around `read_user_wptr` and same IQ-timer dequeue workaround as v7; Tonga erratum handling is easy to miss because EOP pointers are intentionally not rewritten there; SDMA doorbell query remains stubbed.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`
- Purpose: core GFX9 backend and shared library for later variants, implementing queue control, SDMA handling, debug traps, occupancy accounting, trap handler programming, queue reset, and VM/PT mapping.
- Important symbols/configuration: exported helpers `kgd_gfx_v9_acquire_queue/release_queue/get_queue_mask`, HQD/HIQ load/dump/destroy paths, `kgd_gfx_v9_set_pasid_vmid_mapping`, `kgd_gfx_v9_set_wave_launch_stall`, `kgd_gfx_v9_*debug*`, `kgd_gfx_v9_get_cu_occupancy`, `kgd_gfx_v9_hqd_get_pq_addr`, `kgd_gfx_v9_hqd_reset`, and `gfx_v9_kfd2kgd`.
- Dependencies/integration: feeds Arcturus/Aldebaran/GC 9.4.3 backends; touches both `mmhub` and `gfxhub` PT programming, uses RLC safe mode for queue reset, and scans `SPI_CSQ_WF_ACTIVE_STATUS` to estimate CU occupancy.
- Risks/study notes: trap override is deliberately restricted to address-watch OR because trap state is global; occupancy comments explicitly admit VMID/PASID remap races can skew counts; SDMA doorbell query is still stubbed even though queue reset and PQ-address recovery are implemented.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.h`
- Purpose: exported declaration header for the reusable GFX9 helper layer.
- Important symbols/configuration: declares queue lock helpers, HQD/HIQ load/destroy/dump helpers, debug-trap APIs, address-watch APIs, wait-count builders, CU occupancy, trap handler setup, and queue reset/query entry points.
- Dependencies/integration: other ASIC-specific source files compose their `kfd2kgd_calls` tables from these declarations instead of reimplementing shared GFX9 logic.
- Risks/study notes: this header defines a large reuse surface, so changes here ripple into multiple ASIC backends; no visible include guard/type includes in the snippet, so it assumes a controlled inclusion context.
