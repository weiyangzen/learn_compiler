## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gem_submit.c`
Purpose: implements the `DRM_ETNAVIV_GEM_SUBMIT` ioctl path from userspace command stream to scheduled GPU job. It validates submit arguments, copies userspace arrays/stream, looks up GEM BOs under `file->table_lock`, pins/maps them into the submit MMU context, applies relocations, validates perfmon requests, locks reservation objects with ww-mutex rules, installs implicit/explicit fence dependencies, and hands the job to the DRM scheduler.
Important symbols/config: `submit_create`, `submit_lookup_objects`, `submit_lock_objects`, `submit_fence_sync`, `submit_pin_objects`, `submit_reloc`, `submit_perfmon_validate`, `submit_cleanup`, and `etnaviv_ioctl_gem_submit`; local flags `BO_LOCKED`/`BO_PINNED`; feature gates `ETNA_SUBMIT_SOFTPIN`, `ETNA_SUBMIT_NO_IMPLICIT`, `ETNA_SUBMIT_FENCE_FD_IN/OUT`. Dependencies are core DRM GEM/file APIs, `dma_resv`, `dma_fence`/`sync_file`, etnaviv MMU/cmdbuf/scheduler/perfmon helpers, and command validator logic.
Integration role: this is the main producer of `struct etnaviv_gem_submit`, the object later consumed by `etnaviv_sched_push_job()` and `etnaviv_gpu_submit()`. Risks/study notes: late `sync_file_create()` failure happens after scheduler handoff, so cleanup path intentionally differs; softpin is rejected on MMUv1 and cannot coexist with relocs; perfmon writes directly into vmap’d BO memory; lock ordering and `-EDEADLK` retry handling are central to correctness.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gpu.c`
Purpose: owns etnaviv GPU lifecycle, hardware identification, reset/init, runtime PM, IRQ/fence/event handling, hang recovery, thermal frequency scaling, and platform/component binding. It translates raw registers into `gpu->identity`, sets hardware quirks/workarounds, starts the FE idle loop, submits and retires GPU events, and exposes debugfs status.
Important symbols/config: `etnaviv_gpu_get_param`, `etnaviv_hw_identify`, `etnaviv_hw_specs`, `etnaviv_hw_reset`, `etnaviv_gpu_hw_init`, `etnaviv_gpu_init`, `etnaviv_gpu_submit`, `irq_handler`, `etnaviv_gpu_recover_hang`, runtime PM callbacks, and the custom `etnaviv_fence` implementation. Dependencies include generated register headers (`common.xml.h`, `state*.xml.h`), MMU restore/config helpers, cmdbuf construction, scheduler APIs, perfmon sync points, Linux clocks/reset/thermal/runtime PM, and xarray for user fence lookup.
Integration role: central execution engine for all etnaviv submits; scheduler backend calls eventually land here, and IRQs/events complete fences used by GEM and userspace wait ioctls. Risks/study notes: many model/revision-specific hacks are embedded here, so identity/clock-gating changes are high regression risk; `event_free()` calls `pm_runtime_put_autosuspend()`, so event accounting and IRQ ordering matter; sync-point work restarts FE after sideband perfmon operations to avoid IRQ/worker races.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_gpu.h`
Purpose: shared etnaviv GPU state/ABI header. It defines hardware identity data, GPU runtime state, event slots, security modes, MMIO access helpers, and the public function surface used by submit/MMU/scheduler/perfmon code.
Important symbols/config: `struct etnaviv_chip_identity`, `enum etnaviv_sec_mode`, `struct etnaviv_event`, `enum etnaviv_gpu_state`, and `struct etnaviv_gpu`; constants `ETNA_NR_EVENTS`; helpers `gpu_write`, `gpu_read`, `gpu_write_power`, `gpu_read_power`, including the FE double-read workaround and GC300 power-register offset fix. Dependencies are etnaviv cmdbuf/GEM/MMU/driver headers and generated register headers.
Integration role: the common contract tying together platform probe, submit scheduling, MMU restore, PM, fence/event management, and perfmon. Risks/study notes: state fields like `mmu_context`, `completed_fence`, `event_bitmap`, and `freq_scale` are concurrency-sensitive; callers must respect locking implied by helper comments, especially around fence sequencing and MMIO reads.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_hwdb.c`
Purpose: static hardware database for known GPU identities. It fills in full feature/spec fields when register-reported values are incomplete, inconsistent, or intentionally overridden for certain models/revisions.
Important symbols/config: `etnaviv_chip_identities[]` and `etnaviv_fill_identity_from_hwdb()`. Matching keys are `model`, `revision`, plus optionally `product_id`, `customer_id`, and `eco_id`, with `~0U` used as wildcard.
Integration role: `etnaviv_hw_identify()` in `etnaviv_gpu.c` consults this before trusting live feature/spec registers. Risks/study notes: copying the table then restoring original ID fields is deliberate so wildcard entries do not leak `~0U`; stale or incorrect entries would silently change feature exposure, clock-gating choices, and MMU/security behavior.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_iommu.c`
Purpose: implements MMUv1 context allocation and simple single-level page table handling. MMUv1 here is a shared-context design because hardware cannot switch contexts cheaply.
Important symbols/config: `struct etnaviv_iommuv1_context`, `PT_SIZE`, `PT_ENTRIES`, `GPU_MEM_START`, `etnaviv_iommuv1_map/unmap/dump/restore`, `etnaviv_iommuv1_ops`, and `etnaviv_iommuv1_context_alloc`. Mapping is fixed at 4 KiB granularity, and unmap writes the bad-page DMA address.
Integration role: selected by `etnaviv_iommu_global_init()` when the GPU lacks MMUv2 support; `restore()` programs MC page table registers and memory base registers. Risks/study notes: only one shared MMUv1 context is supported, so per-client isolation is limited; contiguous single-entry scatterlists may bypass MMU entirely higher up, which makes memory-base calculations important.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_iommu_v2.c`
Purpose: implements MMUv2 context management with master/slave TLBs, optional secure-mode PTA programming, and 4 KiB PTE creation. It supports independent contexts and FE-triggered MMU/PTA reconfiguration.
Important symbols/config: `MMUv2_PTE_*` flags, `MMUv2_MTLB/STLB_*` index macros, `struct etnaviv_iommuv2_context`, `etnaviv_iommuv2_ensure_stlb`, `map/unmap/dump`, `restore_nonsec`, `restore_sec`, `etnaviv_iommuv2_get_mtlb_addr`, `etnaviv_iommuv2_get_pta_id`, and `etnaviv_iommuv2_context_alloc`. `restore_sec()` uses global PTA memory and secure MMU registers; non-secure restore builds FE commands to configure MMUv2.
Integration role: this is the MMU backend used when `chipMinorFeatures1_MMU_VERSION` is set; submit softpin support also depends on MMUv2. Risks/study notes: secure vs non-secure restore paths diverge materially; `etnaviv_iommuv2_free()` must clear PTA allocation bits; `unmap()` assumes the STLB already exists, so callers rely on valid prior map state.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_mmu.c`
Purpose: higher-level MMU manager shared by v1/v2 backends. It maps GEM scatterlists into GPU VA space, manages eviction/reaping with `drm_mm`, tracks suballocator mappings for cmdbufs, and owns global MMU object lifetime.
Important symbols/config: `etnaviv_context_map/unmap`, `etnaviv_iommu_map`, `etnaviv_iommu_find_iova`, `etnaviv_iommu_insert_exact`, `etnaviv_iommu_map_gem`, `etnaviv_iommu_unmap_gem`, `etnaviv_iommu_get_suballoc_va`, `etnaviv_iommu_context_init`, `etnaviv_iommu_global_init/fini`. Alignment is strictly 4 KiB; soft eviction uses `drm_mm_scan` and only reaps idle mappings with `use == 0`.
Integration role: called from GEM mapping/submission code to obtain IOVAs and from GPU init to create the global MMU state and bad page/PTA allocations. Risks/study notes: mapping reuse and eviction are subtle; `mapping->context` can be cleared by a concurrent reap path, so unmap checks for that; MMUv1 can synthesize suballoc mappings without real PTEs, unlike MMUv2.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_mmu.h`
Purpose: public MMU API and shared data structures. It declares backend ops, global/context structs, protection flags, version enum, and exported mapping/context helpers.
Important symbols/config: `ETNAVIV_PROT_READ/WRITE`, `enum etnaviv_iommu_version`, `struct etnaviv_iommu_ops`, `struct etnaviv_iommu_global`, `struct etnaviv_iommu_context`, `ETNAVIV_PTA_SIZE`, `ETNAVIV_PTA_ENTRIES`, plus `etnaviv_iommu_context_get/put` and backend alloc helpers. The `union` in `etnaviv_iommu_global` captures mutually exclusive MMUv1 vs MMUv2 state.
Integration role: included by GPU, GEM, submit, and backend files as the stable MMU contract. Risks/study notes: `struct etnaviv_iommu_ops` includes an `init` callback that is not used in the visible implementation, while allocation happens via version switch; `cmdbuf_mapping` lifetime is explicitly tied to the context.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_perfmon.c`
Purpose: defines performance-monitor domains/signals and the logic to enumerate, validate, and sample them. Sampling is register-driven and sometimes pipe-aggregated across multiple pixel pipes.
Important symbols/config: `struct etnaviv_pm_signal`, `struct etnaviv_pm_domain`, `struct etnaviv_pm_domain_meta`, helper readers `perf_reg_read`, `pipe_perf_reg_read`, `pipe_reg_read`, special cases `hi_total_cycle_read`/`hi_total_idle_cycle_read`, domain tables `doms_3d`, `doms_2d`, `doms_vg`, and APIs `etnaviv_pm_query_dom`, `etnaviv_pm_query_sig`, `etnaviv_pm_req_validate`, `etnaviv_perfmon_process`. Domains are exposed conditionally by `gpu->identity.features`.
Integration role: submit validation copies userspace PM requests into kernel `pmrs`, and GPU sync points call `etnaviv_perfmon_process()` before/after command execution. Risks/study notes: `etnaviv_perfmon_process()` writes `*(bo + pmr->offset)` even though validation treated `offset` as a byte offset, so this visible code suggests a unit mismatch hazard unless callers preconvert elsewhere; pipe-select routines require `gpu->lock` and must restore pipe 0 to avoid hangs.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_perfmon.h`
Purpose: public perfmon interface. It defines the kernel-side perfmon request payload and exported query/validate/process functions.
Important symbols/config: `struct etnaviv_perfmon_request` with `flags`, `domain`, `signal`, `sequence`, `bo_vma`, and `offset`; prototypes for domain/signal queries and submit-time validation. Dependencies are DRM UAPI structs referenced by the function signatures.
Integration role: used by submit code to stage PM requests and by GPU sync-point code to execute them. Risks/study notes: `offset` semantics should be traced carefully against `etnaviv_perfmon_process()` because visible code does not document whether it is byte- or word-based.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_sched.c`
Purpose: DRM GPU scheduler backend for etnaviv. It arms jobs, allocates user-visible fence IDs, launches hardware submission, detects hangs, triggers core dumps/recovery, and frees completed jobs.
Important symbols/config: module params `job_hang_limit` and `hw_job_limit`; backend callbacks `etnaviv_sched_run_job`, `etnaviv_sched_timedout_job`, `etnaviv_sched_free_job`; `etnaviv_sched_push_job`, `etnaviv_sched_init/fini`. Timeout logic samples FE DMA address and, for 3D, current primitive ID from profiling registers to distinguish forward progress from true hangs.
Integration role: glue layer between `etnaviv_gem_submit` objects and `drm_gpu_scheduler`, with returned finished fences becoming both object-reservation fences and user fence handles. Risks/study notes: push order is serialized by `gpu->sched_lock` to preserve sched-fence/user-fence ordering; timeout recovery stops the scheduler, resets hardware, resubmits jobs, and restarts scheduling, so fence/state consistency is critical.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/etnaviv_sched.h`
Purpose: minimal scheduler header. It provides the submit-to-sched-job cast helper and declares scheduler lifecycle/push functions.
Important symbols/config: `to_etnaviv_submit()`, `etnaviv_sched_init`, `etnaviv_sched_fini`, `etnaviv_sched_push_job`. Dependency is `drm/gpu_scheduler.h`.
Integration role: shared by submit and GPU code to avoid open-coding the container conversion. Risks/study notes: very small surface, but the `container_of` assumption means `struct etnaviv_gem_submit` layout is part of the implicit contract.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/state.xml.h`
Purpose: autogenerated register/mask header for large parts of Vivante FE/GL/NFE/NN/state programming. It is ABI-relevant in practice because driver code hardcodes hardware programming through these macros.
Important symbols/config: FE command/DMA registers (`VIVS_FE_COMMAND_*`, `VIVS_FE_DMA_*`), GL/event/cache/semaphore/fence registers, varying/component enums, and many bitfield macros. The header explicitly records source XML inputs and generation provenance.
Integration role: included by GPU, perfmon, scheduler, and likely command buffer builders elsewhere; it provides the numeric register contract. Risks/study notes: autogenerated headers should not be hand-edited; duplicated macro names and cut-through register exposure mean callers must pick the right generation-specific macro set.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/state_3d.xml.h`
Purpose: cut-down autogenerated 3D-specific register header. It exposes shader, cache, CL/compute, and varyings-related register constants used by 3D setup code.
Important symbols/config: `VIVS_CL_*`, `VIVS_PA_VS_OUTPUT_COUNT`, `VIVS_PS_*`, `VIVS_SH_CONFIG`, `VIVS_VS_*`, `VIVS_TS_FLUSH_CACHE`, `VIVS_NTE_DESCRIPTOR_FLUSH`. It includes both value enums and bitfield constructor macros.
Integration role: visible etnaviv files include it indirectly for hardware programming and validation decisions. Risks/study notes: file is explicitly “cut-down”, so research on missing 3D registers must not assume completeness from this subset.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/state_blt.xml.h`
Purpose: cut-down autogenerated BLT-state register header. Very small visible subset.
Important symbols/config: `VIVS_BLT_SET_COMMAND`, `VIVS_BLT_ENABLE`, `VIVS_BLT_ENABLE_ENABLE`. Integration role is any BLT engine programming in the broader driver.
Risks/study notes: this file exposes almost no context here; it is clearly only a reduced slice of the generated BLT register space.

## `sources/bpf-next/drivers/gpu/drm/etnaviv/state_hi.xml.h`
Purpose: autogenerated high-level/common register header for clocking, interrupts, chip identity, MMUv2, PM, MC profiling, and memory controller configuration. This is the most central numeric register contract for the visible etnaviv code.
Important symbols/config: `VIVS_HI_CLOCK_CONTROL`, `VIVS_HI_IDLE_STATE`, interrupt bits, chip ID/feature/spec registers, `VIVS_PM_*`, `VIVS_MMUv2_*`, `VIVS_MC_*`, and profiling mux values such as `VIVS_MC_PROFILE_CONFIG*`. The macro set underpins GPU reset/identify, perfmon, MMU restore, and hang detection logic.
Integration role: used extensively by `etnaviv_gpu.c`, `etnaviv_iommu_v2.c`, and `etnaviv_perfmon.c`. Risks/study notes: many feature/workaround branches in the C files directly depend on these bit meanings; version skew between generated headers and driver expectations would be high impact.

## `sources/bpf-next/drivers/gpu/drm/exynos/Kconfig`
Purpose: build-time feature selection for the Exynos DRM stack. It defines the top-level `DRM_EXYNOS` tristate, platform dependencies, selected helper subsystems, and per-block booleans for CRTCs, encoders/bridges, and sub-drivers.
Important symbols/config: `DRM_EXYNOS`, `DRM_EXYNOS5433_DECON`, `DRM_EXYNOS7_DECON`, `DRM_EXYNOS_DP`, `DRM_EXYNOS_HDMI`, `DRM_EXYNOS_G2D`, `DRM_EXYNOS_IPP` and related image-processing blocks. Dependencies tie features to framebuffer conflicts, platform arches, and helper subsystems like `DRM_PANEL`, `DRM_MIPI_DSI`, and `DRM_ANALOGIX_DP`.
Integration role: controls which objects from `drivers/gpu/drm/exynos/Makefile` are compiled and which helper frameworks become available. Risks/study notes: some options auto-select others (`DRM_EXYNOS_IPP`, helper libraries), so feature enablement has non-local build effects.

## `sources/bpf-next/drivers/gpu/drm/exynos/Makefile`
Purpose: object composition for the Exynos DRM module. It maps Kconfig symbols onto the final `exynosdrm` built objects.
Important symbols/config: base `exynosdrm-y` core objects plus conditional additions keyed by `CONFIG_DRM_EXYNOS_*`; final aggregation via `obj-$(CONFIG_DRM_EXYNOS) += exynosdrm.o`. It directly shows that the visible DECON and DP sources are modular subcomponents under the same driver.
Integration role: build glue between Kconfig and actual compiled translation units. Risks/study notes: useful for tracing feature reachability; if a symbol is unset, the corresponding source can be ignored for runtime behavior in that build.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos5433_drm_decon.c`
Purpose: Exynos5433 DECON CRTC/display controller driver. It manages plane/window programming, timing/triggers, vblank/TE IRQs, runtime PM, per-output-mode differences (LCD vs HDMI, RGB vs I80), and component binding into Exynos DRM.
Important symbols/config: `struct decon_context`, window constants `WINDOWS_NR`, `PRIMARY_WIN`, `CURSON_WIN`, output flags `I80_HW_TRG`/`IFTYPE_HDMI`, helpers like `decon_commit`, `decon_update_plane`, `decon_atomic_enable/disable`, `decon_get_frame_count`, `decon_swreset`, IRQ handlers, runtime PM ops, and DT matches `samsung,exynos5433-decon` / `...-tv`. Dependencies are Exynos DRM plane/CRTC/DMA helpers, clock/regmap/syscon infrastructure, and register definitions from `regs-decon5433.h`.
Integration role: supplies one Exynos CRTC implementation, allocates multiple planes, registers DMA/IOMMU participation, and emits vblank events into DRM core. Risks/study notes: frame-count logic is timing-sensitive and compensates differently for I80 vs RGB/interlaced paths; burst-length reduction for narrow buffers is a hardware stability workaround; IRQ availability determines whether a mode is valid.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos7_drm_decon.c`
Purpose: Exynos7/7870 DECON driver for a smaller two-window controller. It performs mode timing setup, window shadow-protection, vblank waiting, plane programming, runtime PM clock management, and optional DPI encoder hookup.
Important symbols/config: `struct decon_data` abstracts SoC register layout shifts, `struct decon_context`, `WINDOWS_NR`, `decon_shadow_protect_win`, `decon_wait_for_vblank`, `decon_commit`, `decon_enable/disable_vblank`, `decon_update_plane`, `decon_init`, and DT match data for `samsung,exynos7-decon` / `samsung,exynos7870-decon`. Dependencies are Exynos DRM plane/CRTC/DMA APIs, register macros from `regs-decon7.h`, clock APIs, and optionally `exynos_dpi_probe/bind/remove`.
Integration role: another Exynos CRTC backend selected by DT/Kconfig, with different window counts and register layout than the 5433 implementation. Risks/study notes: shadow-protection sequencing is central because updates latch at vsync; `decon_clear_channels()` waits for vblank to finish disable, which can timeout; burst-length fallback again encodes a hardware-specific tearing/IOMMU workaround.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_dp.c`
Purpose: Exynos-specific wrapper around the generic Analogix DP bridge driver. It wires Exynos DRM encoder/clock control and optional panel/bridge discovery into Analogix DP platform callbacks.
Important symbols/config: `struct exynos_dp_device`, platform callbacks `exynos_dp_poweron/poweroff`, `exynos_dp_get_modes`, `exynos_dp_bridge_attach`, bind/unbind flow, DT parsing via `of_get_videomode` and `drm_of_find_panel_or_bridge`, and runtime PM hooks forwarding to `analogix_dp_suspend/resume`. Dependencies are DRM bridge/panel/of helpers, `analogix_dp_*` APIs, and Exynos CRTC clock-enable helpers.
Integration role: contributes an Exynos encoder/bridge component when `CONFIG_DRM_EXYNOS_DP` is enabled; it delegates low-level DP transport to the Analogix driver while keeping Exynos-specific topology/clock integration local. Risks/study notes: connector creation is skipped when a downstream bridge exists; the probe path intentionally reuses `drvdata` only until component setup, because Analogix later takes over device-private ownership.
