## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vkms.c`
- Purpose: embeds a minimal virtual KMS implementation inside `amdgpu`, giving devices without usable display hardware an atomic DRM display path with a simulated vblank source.
- Important symbols/config: `amdgpu_vkms_vblank_simulate()` drives `hrtimer`-based vblank; `amdgpu_vkms_enable_vblank()/disable_vblank()/get_vblank_timestamp()` connect to DRM vblank core; `amdgpu_vkms_conn_get_modes()` exposes a fixed set of CVT-generated modes and prefers `XRES_DEF`/`YRES_DEF`; `amdgpu_vkms_mode_funcs` wires framebuffer creation and atomic helpers; `amdgpu_vkms_ip_block` registers the block as `AMD_IP_BLOCK_TYPE_DCE`.
- Dependencies: heavy use of DRM helpers (`atomic`, `simple_kms`, `vblank`, GEM framebuffer helpers), plus `amdgpu_bo` pin/GART allocation, display mode property creation, and legacy DCE disable hooks (`dce_v6/v8/v10_0_disable_dce`).
- Integration role: `sw_init` allocates per-CRTC `amdgpu_vkms_output`, configures mode limits/shadow preference, creates planes/CRTCs/connectors/encoders, initializes DRM vblank polling, and marks mode config initialized; `hw_init` disables real DCE blocks on supported ASICs.
- Risks: framebuffer prepare/cleanup pins BOs and allocates GART even though scanout is virtual, so correctness still depends on core BO lifecycle; `amdgpu_vkms_plane_atomic_update()` is intentionally empty, so only timing/event semantics are modeled; partial init failures in `sw_init` return early without local unwind of already-created outputs, relying on later global cleanup.
- Study notes: follow the path `output_init -> plane_init/crtc_init/connector_init`; the “virtual” behavior is mostly DRM plumbing plus timer-driven vblank, not a software compositor.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vkms.h`
- Purpose: small interface/header for the virtual KMS block.
- Important symbols/config: default/preferred resolution macros `XRES_DEF/YRES_DEF`, hard mode limits `XRES_MAX/YRES_MAX`, `drm_crtc_to_amdgpu_vkms_output()` container helper, exported `amdgpu_vkms_ip_block`.
- Dependencies: depends on `struct amdgpu_crtc`, DRM connector/encoder types, and `ktime_t`.
- Integration role: `struct amdgpu_vkms_output` bundles the per-output objects used by `amdgpu_vkms.c`: `amdgpu_crtc`, `drm_encoder`, `drm_connector`, plus `period_ns`.
- Risks: `event` field exists in the struct but visible code sends events through `crtc->state->event`; this field appears unused in this subset and is worth checking for dead-state or future coupling.
- Study notes: treat this as the object model for one virtual display pipeline instance per CRTC.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm.c`
- Purpose: core GPU virtual memory manager for BO-to-VA mapping, page-table lifecycle, validation, fault handling, VMID/TLB coordination, per-VM accounting, and PASID lookup.
- Important symbols/config: interval tree over `amdgpu_bo_va_mapping`; VM BO state machine helpers (`_evicted`, `_moved`, `_idle`, `_invalidated`, `_relocated`, `_done`); `amdgpu_vm_validate()`, `amdgpu_vm_update_range()`, `amdgpu_vm_bo_update()`, `amdgpu_vm_handle_moved()`, `amdgpu_vm_clear_freed()`, `amdgpu_vm_flush()`, `amdgpu_vm_handle_fault()`, `amdgpu_vm_init()/fini()`, `amdgpu_vm_manager_init()/fini()`.
- Dependencies: deep coupling to TTM/DRM reservation objects and fences, scheduler entities, page-table backends via `vm->update_funcs`, KFD/SVM, XGMI, GMC flush/mapping hooks, ring submission, and xarray PASID tracking.
- Integration role: owns the high-level VM state machine while delegating actual PTE/PDE writes to CPU or SDMA backends and hierarchy walking/allocation to `amdgpu_vm_pt.c`; also exposes ioctl-level VMID reservation and fault-recovery entry points.
- Risks: many paths depend on correct reserve/lock ordering (`status_lock`, `eviction_lock`, root BO resv, per-BO resv); failure paths in validation/update can leave BOs on transitional lists until next recovery; unlocked invalidation/TLB fencing logic is subtle and easy to regress.
- Study notes: read in layers: 1) BO state lists, 2) map/unmap/update APIs, 3) submission-time validate/flush flow, 4) init/fini and PASID fault path. The comments around `generation`, `tlb_seq`, and “always valid” BOs explain most control flow.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm.h`
- Purpose: public/internal contract for AMDGPU GPUVM state, page-table flags, update backends, and manager/VM structures.
- Important symbols/config: PTE/PDE bit definitions across ASIC generations (`AMDGPU_PTE_*`, `AMDGPU_PDE_*`, `AMDGPU_VM_NORETRY_FLAGS*`), VMHUB numbering macros, reserved VA regions, `AMDGPU_VM_USE_CPU_FOR_*`, `enum amdgpu_vm_level`, `struct amdgpu_vm`, `struct amdgpu_vm_manager`, `struct amdgpu_vm_update_params`, `struct amdgpu_vm_update_funcs`.
- Dependencies: includes DRM scheduler/file, TTM BO, Linux xarray/kfifo/rbtree, AMDGPU sync/ring/TTM headers.
- Integration role: centralizes shared state used by `amdgpu_vm.c`, CPU/SDMA update backends, page-table walker code, and fault/TLB helpers. Inline helpers like `amdgpu_vm_tlb_seq()` and eviction lock wrappers encode concurrency rules.
- Risks: header bakes in hardware-version-specific flag layouts via macros such as `AMDGPU_PTE_PRT_FLAG(adev)` and `AMDGPU_PDE_PTE_FLAG(adev)`; misuse can silently program wrong bits on newer IP. `struct amdgpu_vm` is large and stateful, so consumers must respect ownership rules documented in comments.
- Study notes: this file is the map for the subsystem. Understand flag macros, the BO state lists inside `struct amdgpu_vm`, and the backend abstraction before reading implementation files.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_cpu.c`
- Purpose: CPU-based implementation of the VM page-table update backend.
- Important symbols/config: `amdgpu_vm_cpu_map_table()` forces `AMDGPU_GEM_CREATE_CPU_ACCESS_REQUIRED` and kmaps tables; `amdgpu_vm_cpu_prepare()` waits on sync fences; `amdgpu_vm_cpu_update()` writes PTE/PDEs directly with `amdgpu_gmc_set_pte_pde()`; `amdgpu_vm_cpu_commit()` increments `tlb_seq` on flush, issues `mb()`, and flushes HDP unless a reset is already in progress.
- Dependencies: uses `amdgpu_vm_map_gart()` for system-memory mappings, reservation waits on table BOs, reset-domain semaphore, and GMC programming hook.
- Integration role: plugged into `vm->update_funcs` when `vm_update_mode` selects CPU updates, especially for large-BAR or compute configurations.
- Risks: correctness depends on all page tables being CPU-mapped beforehand and on ordering from `mb()` plus HDP flush; commit intentionally skips HDP flush when reset-domain read lock cannot be taken, so reset-time visibility relies on external reset semantics.
- Study notes: this is the simple backend. Compare it against `amdgpu_vm_sdma.c` to separate “what gets updated” from “how updates are transported.”

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_pt.c`
- Purpose: page-directory/page-table hierarchy management and range update walker for GPUVM.
- Important symbols/config: `amdgpu_vm_pt_cursor` and helpers (`_start`, `_descendant`, `_sibling`, `_ancestor`, DFS walkers) encode traversal; `amdgpu_vm_pt_clear()` initializes new tables; `amdgpu_vm_pt_create()/pt_alloc()/pt_free_root()` manage PD/PT BOs; `amdgpu_vm_pde_update()` updates parent PDEs; `amdgpu_vm_ptes_update()` is the main range writer; `amdgpu_vm_pte_fragment()` chooses fragment size for large-page/TLB efficiency.
- Dependencies: relies on `vm->update_funcs`, `amdgpu_gmc_get_vm_pde()/get_pde_for_bo()/override_vm_pte_flags()`, BO creation helpers, and VM state lists.
- Integration role: this is the hierarchy-aware engine beneath `amdgpu_vm_update_range()`: allocate missing tables, choose the correct level, program huge-page or leaf entries, and defer freeing covered subtrees until after TLB flush.
- Risks: traversal/update logic is intricate, especially the unlocked-unmap path, fragment/level comparisons, and subtree free-on-cover behavior; subtle off-by-one mistakes here would corrupt page tables rather than fail loudly.
- Study notes: start with the cursor helpers, then read `amdgpu_vm_ptes_update()` slowly. The fragment comments explain why updates sometimes target higher PDE levels instead of leaf PTs.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_sdma.c`
- Purpose: SDMA-based implementation of the VM page-table update backend.
- Important symbols/config: `AMDGPU_VM_SDMA_MIN_NUM_DW/MAX_NUM_DW` bound IB sizing; `amdgpu_vm_sdma_alloc_job()` allocates paging jobs on immediate/delayed pools; `prepare/commit` translate sync objects into scheduler jobs/fences; `amdgpu_vm_sdma_update()` emits direct set-PTE commands or copies a CPU-built PTE array into VRAM via SDMA.
- Dependencies: uses `amdgpu_job_alloc_with_ib`, scheduler entities from `vm->immediate/delayed`, ring-specific VM PTE funcs (`copy_pte`, `write_pte`, `set_pte_pde`), and reservation-object dependency walking for PD/PT BOs.
- Integration role: alternate backend selected through `vm->update_funcs` for GPU-side page-table updates; integrates tightly with fence bookkeeping so delayed updates can gate later TLB flush logic.
- Risks: IB space accounting is manual (`num_dw_left`, padding, PTE payload stored at end of IB); dependency and commit splitting across multiple jobs is easy to misread and a likely regression point if op sizes change.
- Study notes: the key distinction from the CPU path is batching and fence semantics. Follow `prepare -> update -> commit` and pay attention to how unlocked updates swap `vm->last_unlocked`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vm_tlb_fence.c`
- Purpose: asynchronous fence wrapper that turns “page-table update completed” into “PASID-specific GPU TLB flush completed.”
- Important symbols/config: `struct amdgpu_tlb_fence` stores base fence, dependency, work item, device, and PASID; `amdgpu_tlb_fence_work()` waits dependency, calls `amdgpu_gmc_flush_gpu_tlb_pasid(..., 2, true, 0)`, sets fence error on failure, then signals; `amdgpu_vm_tlb_fence_create()` allocates the fence or falls back to synchronous waiting/flushing on OOM.
- Dependencies: Linux `dma_fence`, generic workqueue, GMC TLB flush hook, `vm->tlb_fence_context` and `tlb_seq`.
- Integration role: used by `amdgpu_vm_tlb_flush()` when `need_tlb_fence` is set, so PT BO lifetimes can be tied to an explicit post-update TLB invalidation fence.
- Risks: work runs on the generic workqueue with a visible `TODO` about needing a dedicated queue; flush is hardcoded to `pasid` and `xcc 0` in this file, so wider partition/multi-instance behavior is outside this implementation.
- Study notes: small file, but important for understanding why some VM updates add a bookkeeping fence to the root reservation object instead of relying only on update completion.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vpe.c`
- Purpose: brings up and operates the VPE (Video Processing Engine) IP block, including firmware, ring submission, DPM programming, power management, reset, and sysfs exposure.
- Important symbols/config: `amdgpu_vpe_configure_dpm()` derives four FW DPM levels and ratio registers from PM clock tables; `amdgpu_vpe_init_microcode()` loads VPE firmware and registers PSP load metadata; `vpe_ring_funcs` defines the ring ABI (`emit_ib`, `emit_fence`, `emit_pipeline_sync`, `emit_vm_flush`, preemption, begin/end use, reset); `vpe_ip_funcs` exposes lifecycle hooks.
- Dependencies: firmware APIs, PM/DPM, PSP firmware loader, SOC15 flush helpers, ring/IB/fence infrastructure, doorbells/MMIO register access, powergating, and IP-version-specific VPE v6.1 helpers.
- Integration role: registers a dedicated `AMDGPU_RING_TYPE_VPE` ring on `MMHUB0`, supports VM flushes for submitted jobs, lazily powers VPE on first use, and schedules idle power-down through delayed work.
- Risks: ring control mixes doorbell and MMIO modes and duplicates some writes in collaborate mode; preemption/reset/powergating sequencing is timing-sensitive; DPM setup silently falls back to disabling DPM on invalid clock-table input.
- Study notes: read as two halves: 1) block lifecycle (`early_init/sw_init/hw_init/...`), 2) ring packet encoding (`vpe_ring_emit_*`). The ring function table is the best summary of what the hardware queue supports.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vpe.h`
- Purpose: interface/header for the VPE block.
- Important symbols/config: `AMDGPU_MAX_VPE_INSTANCES`, `struct vpe_funcs` virtualizes ASIC-specific hooks, `struct vpe_regs` names register slots the generic code uses, `struct amdgpu_vpe` stores ring/IRQ/fw/cmdbuf/work/DPM state, and helper macros dispatch through `vpe->funcs`.
- Dependencies: AMDGPU ring/IRQ types and `vpe_6_1_fw_if.h`.
- Integration role: lets generic VPE code in `amdgpu_vpe.c` call family-specific register layout and microcode/ring operations without hardcoding per-IP details everywhere.
- Risks: the macro-heavy dispatch style hides missing-function cases by returning `0`, which simplifies call sites but can also mask incomplete backends if not validated by init logic.
- Study notes: use this alongside `amdgpu_vpe.c`: the header defines the abstraction boundary, while the `.c` file fills in common policy and one IP block version.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vram_mgr.c`
- Purpose: TTM VRAM resource manager built on `drm_buddy`/`gpu_buddy`, plus sysfs reporting and VRAM export helpers.
- Important symbols/config: sysfs attributes report total/visible/used/vendor VRAM; `amdgpu_vram_mgr_new()/del()` allocate/free VRAM blocks with placement flags like contiguous/topdown/cleared; `amdgpu_vram_mgr_reserve_range()` and reservation lists support fixed VRAM reservations; `amdgpu_vram_mgr_alloc_sgt()/free_sgt()` export VRAM as DMA-mapped scatter-gather tables; `amdgpu_vram_mgr_vis_usage()` tracks CPU-visible usage.
- Dependencies: TTM resource manager APIs, DRM buddy allocator, DMA mapping, `amdgpu_res_cursor`, GMC visible-VRAM sizing, and device cgroup region registration.
- Integration role: this is the allocator behind VRAM-backed BO placement. It also exposes bookkeeping for debugging/sysfs and provides task attribution for allocated VRAM blocks.
- Risks: allocation policy has many knobs (`CONTIGUOUS`, DCC alignment trim, topdown, restricted ranges), so placement bugs can be policy-dependent; `fini()` returns early if eviction fails, leaving manager state intact; visible-usage accounting depends on block-list consistency.
- Study notes: focus on `amdgpu_vram_mgr_new()` first. It shows how BO flags translate into buddy-allocation flags and how contiguous/DCC-special cases are handled.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_vram_mgr.h`
- Purpose: header for the VRAM buddy-based resource manager.
- Important symbols/config: `struct amdgpu_vram_mgr`, `struct amdgpu_vram_mgr_resource`, lightweight task attribution structs, block helpers `amdgpu_vram_mgr_block_start()/block_size()/is_cleared()`, cast helper `to_amdgpu_vram_mgr_resource()`, and `amdgpu_vram_mgr_set_cleared()`.
- Dependencies: Linux `gpu_buddy` and TTM resource types.
- Integration role: defines the per-allocation metadata (`blocks`, buddy flags, owning task info) consumed by the `.c` file and by callers that need block/task introspection.
- Risks: the header exposes low-level block helpers directly, so consumers can become coupled to buddy internals; `set_cleared()` only flips a software flag and warns if already set.
- Study notes: small but useful for decoding the resource object returned by VRAM allocations and for understanding debug/query helpers.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_xcp.c`
- Purpose: manages XCP compute partitions: partition metadata, lifecycle transitions, per-partition DRM device nodes, scheduler selection, sysfs configuration/metrics, and partition-mode switching.
- Important symbols/config: transition helpers (`amdgpu_xcp_prepare_suspend/resume`, etc.); `amdgpu_xcp_init()` populates per-partition IP block masks and memory IDs; `amdgpu_xcp_switch_partition_mode()/query_partition_mode()` coordinate with backend ops; `amdgpu_xcp_select_scheds()` chooses schedulers and load-balances when a file has no fixed partition; sysfs exposes supported partition/NPS configs and per-partition metrics.
- Dependencies: DRM device registration/unplug, alternate partition driver from `../amdxcp/amdgpu_xcp_drv.h`, KFD reinit on partition switch, scheduler/ring metadata, UID helpers, and device-specific `xcp_mgr->funcs`.
- Integration role: provides the glue between hardware partitioning and user-visible render nodes/scheduling. It also tags rings with `xcp_id` and rebuilds scheduler lists after topology changes.
- Risks: heavy reliance on callback tables means behavior varies by device-specific backend; partition switching temporarily sets mode to `TRANS` and mutates sysfs-visible state under lock; device-node redirection rewires DRM internals and is sensitive to registration/unplug ordering.
- Study notes: read in three chunks: 1) partition state transitions and topology build, 2) scheduler/device-node mapping, 3) sysfs config/metrics plumbing.
