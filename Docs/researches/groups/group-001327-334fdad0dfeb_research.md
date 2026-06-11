## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_object.c`
- Purpose: core AMDGPU buffer-object implementation on top of DRM GEM + TTM. It creates, places, pins, maps, migrates, syncs, and destroys `struct amdgpu_bo` instances for VRAM/GTT/system/special domains.
- Important symbols: `amdgpu_bo_create*()` family handles kernel/user/VM/ISP BO creation; `amdgpu_bo_placement_from_domain()` translates GEM domains and BO flags into `ttm_place[]`; `amdgpu_bo_pin()/unpin()` enforce fixed placement and maintain `adev->{vram,gart,visible}_pin_size`; `amdgpu_bo_kmap()/kunmap()` provide CPU mappings; `amdgpu_bo_gpu_offset*()` compute GPU-visible addresses.
- Configuration/flags: many behaviors are flag-driven, especially `AMDGPU_GEM_CREATE_CPU_ACCESS_REQUIRED`, `NO_CPU_ACCESS`, `VRAM_CONTIGUOUS`, `PREEMPTIBLE`, `VRAM_WIPE_ON_RELEASE`, `VRAM_CLEARED`, `CPU_GTT_USWC`. Domain handling includes VRAM/GTT/CPU/GDS/GWS/OA/DOORBELL and special fallback logic.
- Dependencies: heavily coupled to TTM (`ttm_bo_init_reserved`, `ttm_bo_validate`, `ttm_resource_manager`), DRM GEM/PRIME/dma-buf, AMDGPU VM (`amdgpu_vm_bo_move`), KFD, VRAM manager, sync/fence code, and architecture WC support.
- Integration role: this is the memory-management glue used by user GEM ioctls, internal kernel allocations, ISP import paths, GPUVM bookkeeping, fdinfo/debugfs accounting, and release-time security wiping.
- Risks: reservation and pinning rules are strict; many helpers assume caller holds reservation or pin state. `amdgpu_bo_gpu_offset()` warns on invalid states. Imported dma-bufs are constrained to GTT pinning. Release/fault paths mix migration, eviction, and fence handling, so ordering bugs would be severe.
- Study notes: follow the lifecycle `create -> reserve -> pin/map -> use -> unpin/unreserve -> unref`. Pay attention to how placement is rewritten during pinning/fault handling and how visible-VRAM versus full-VRAM accounting changes behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_object.h`
- Purpose: public BO declarations and small inline helpers for AMDGPU memory objects, VM mappings, and suballocator helpers.
- Important symbols: `struct amdgpu_bo_param` carries creation policy; `struct amdgpu_bo` embeds `ttm_buffer_object` plus placement, flags, VM metadata, parent pointer, notifier/KFD state; `struct amdgpu_bo_user` adds tiling/metadata; `struct amdgpu_bo_vm` adds flexible VM page-table entries.
- Configuration/constants: `AMDGPU_BO_INVALID_OFFSET`, `AMDGPU_BO_MAX_PLACEMENTS`, `AMDGPU_AMDKFD_CREATE_USERPTR_BO`. `amdgpu_mem_type_to_domain()` is the canonical mem_type/domain translation visible in many call sites.
- Dependencies: includes `amdgpu.h`, DRM UAPI domain bits, TTM types, optional `mmu_notifier`, and suballoc manager types.
- Integration role: defines the ABI between callers and `amdgpu_object.c`, including creation, mapping, sync, move notification, and preferred-domain helpers. Also exposes SA-suballocation helpers used by other subsystems.
- Risks: `AMDGPU_BO_MAX_PLACEMENTS` is only 3, so placement generation in the `.c` file depends on careful domain combinations. Several comments encode locking rules; violating them would race reservation or VM state.
- Study notes: the lock/ownership comments on `amdgpu_bo_va` and `amdgpu_bo` are important; this header documents what state is protected by BO reservation versus VM reservation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_pll.c`
- Purpose: computes display PLL divider settings and selects shareable PPLLs across CRTCs.
- Important symbols: `amdgpu_pll_compute()` is the main algorithm; helpers `amdgpu_pll_reduce_ratio()` and `amdgpu_pll_get_fb_ref_div()` normalize target ratios and clamp feedback/reference dividers. `amdgpu_pll_get_use_mask()`, `amdgpu_pll_get_shared_dp_ppll()`, and `amdgpu_pll_get_shared_nondp_ppll()` inspect live CRTC usage.
- Configuration/logic: behavior is controlled by `struct amdgpu_pll` flags such as `AMDGPU_PLL_USE_FRAC_FB_DIV`, `USE_REF_DIV`, `USE_POST_DIV`, `IS_LCD`, and `PREFER_MINM_OVER_MAXP`. SI-family hardware gets a stricter `ref_div_max` rule.
- Dependencies: DRM CRTC list iteration, AtomBIOS encoder mode queries, divider utilities (`DIV_ROUND_*`, `gcd`, `clamp`, `abs`).
- Integration role: supports mode-setting / encoder programming by converting requested dot clocks into hardware dividers and by reusing PLLs when DP or matching non-DP timings allow it.
- Risks: divider arithmetic is integer-only and flag-sensitive; incorrect bounds or unit assumptions would produce unstable clocks. Non-DP sharing requires exact clock/spread-spectrum matches and connector checks.
- Study notes: `freq` handling changes when fractional feedback is enabled (`freq` vs `freq / 10`), so unit tracking matters when reading logs and divider outputs.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_pll.h`
- Purpose: narrow interface for PLL calculation and PLL-sharing queries.
- Important symbols: prototypes for `amdgpu_pll_compute()`, `amdgpu_pll_get_use_mask()`, `amdgpu_pll_get_shared_dp_ppll()`, `amdgpu_pll_get_shared_nondp_ppll()`.
- Dependencies: relies on `struct amdgpu_device`, `struct amdgpu_pll`, and DRM CRTC types from included headers elsewhere.
- Integration role: separates display code from the implementation details in `amdgpu_pll.c`.
- Risks/study notes: header is minimal; the real constraints live in `struct amdgpu_pll` flags and the display pipeline code that supplies those structures.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_pmu.c`
- Purpose: registers AMDGPU perf PMUs and sysfs event descriptors for supported ASIC/IP combinations, then routes perf operations to DF/XGMI counter backends.
- Important symbols: `struct amdgpu_pmu_entry` tracks one PMU device node; static config tables (`vega20_config`, `df_vega20_config`, `arcturus_config`) define formats/events/types; perf callbacks are `amdgpu_perf_event_init/start/read/stop/add/del`.
- Configuration: PMU exposure differs by ASIC and PMU type. `AMDGPU_PMU_PERF_TYPE_ALL` uses the raw config `type` field at bits `56-63`; PMU-specific nodes like DF omit that field. Sysfs entries are auto-built from `amdgpu_pmu_attr` tables.
- Dependencies: Linux perf core, sysfs attribute groups, ASIC-type detection, and `adev->df.funcs->{pmc_start,pmc_stop,pmc_get_count}` for actual hardware access.
- Integration role: connects `perf` userspace to AMDGPU Data Fabric/XGMI counters and exposes discoverable event strings under `/sys/bus/event_source/devices/...`.
- Risks: the implementation only supports a small hardcoded event set. Error handling is mostly allocation/registration based; unsupported `config_base` values silently do little. Counter ownership is delegated to DF callbacks, so wrong `idx` handling there would break accounting.
- Study notes: understand the distinction between PMU-typed and event-config-typed devices; that explains why some sysfs event strings include `type=0x...` and some do not.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_pmu.h`
- Purpose: defines PMU perf types, raw config type encoding, and init/fini entry points.
- Important symbols: `enum amdgpu_pmu_perf_type`, `enum amdgpu_pmu_event_config_type`, `AMDGPU_PMU_EVENT_CONFIG_TYPE_SHIFT`, `AMDGPU_PMU_EVENT_CONFIG_TYPE_MASK`.
- Dependencies: consumed by `amdgpu_pmu.c` and by any code preparing perf raw configs.
- Integration role: documents that `AMDGPU_PMU_PERF_TYPE_ALL` multiplexes multiple event families through the top byte of `attr.config`.
- Risks/study notes: the raw-config encoding is part of the userspace contract for these PMUs; changing the shift/mask would break perf tooling.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_preempt_mgr.c`
- Purpose: implements a simple TTM resource manager for preemptible memory and exposes usage through sysfs.
- Important symbols: `amdgpu_preempt_mgr_new()` allocates a dummy `ttm_resource` with `start = AMDGPU_BO_INVALID_OFFSET`; `amdgpu_preempt_mgr_init()/fini()` register/unregister manager `AMDGPU_PL_PREEMPT`; `mem_info_preempt_used_show()` reports current usage.
- Configuration: manager size is initialized to `1 << 30`; `use_tt = true`; no real address-space allocation is performed, only usage accounting.
- Dependencies: TTM resource-manager API, device sysfs, `adev->mman.preempt_mgr`.
- Integration role: supports BOs created with `AMDGPU_GEM_CREATE_PREEMPTIBLE`, letting the driver account for this special pool separately from normal GTT/VRAM.
- Risks: because allocation is effectively unbounded except by configured manager size/accounting, correctness depends on higher-level policy rather than real address assignment. `fini()` bails out if eviction fails, leaving cleanup incomplete.
- Study notes: this is intentionally not a normal address allocator; read it as a quota/accounting manager.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_psp.c`
- Purpose: main Platform Security Processor orchestration layer. It selects PSP backend ops by MP0 IP version, loads firmware, manages TMR/rings/command buffers, loads Trusted Applications, exposes firmware-update/debug hooks, and handles suspend/resume/reset flows.
- Important symbols: initialization pipeline is `psp_early_init()` -> `psp_sw_init()` -> `psp_hw_init()`/`psp_load_fw()`. Command submission centers on `acquire_psp_cmd_buf()`, `psp_cmd_submit_buf()`, `psp_ring_cmd_submit()`. Firmware loaders include `psp_init_{sriov,sos,ta,cap,toc,asd}_microcode()`, `psp_execute_ip_fw_load()`, `psp_load_non_psp_fw()`, `psp_load_smu_fw()`. TA/session management is via `psp_ta_load/invoke/unload()` plus XGMI/RAS/HDCP/DTM/RAP/securedisplay wrappers.
- Configuration/versioning: behavior is highly ASIC/IP-version specific. `psp_early_init()` switches on `amdgpu_ip_version(MP0_HWIP, 0)` to choose `psp_v*_*_set_psp_funcs`, autoload capability, TMR mode, IFWI/PD update support, and centralized PMFW cstate management. SR-IOV VFs have many bypasses and different microcode paths.
- Dependencies: firmware loader helpers, DRM device lifetime helpers, BO allocation APIs, XGMI/RAS/securedisplay/atom firmware code, PM runtime, TTM VRAM reservation helpers, debugfs/sysfs, and hardware register access macros.
- Integration role: PSP is the secure firmware-loading/control plane for the driver. It brokers loading of non-PSP firmware, secure TAs, topology/security services, IFWI/USB-C PD updates, and some memory-partitioning or perfmon configuration commands.
- Risks: this file is full of cross-subsystem sequencing constraints. TMR setup order changes when PMFW owns DF cstate management; ring buffers/fence buffers must stay coherent; many paths special-case reset/suspend/SR-IOV. Failure handling often logs and continues for optional TAs but hard-fails boot firmware stages.
- Study notes: read in layers: 1) IP-version selection, 2) BO-backed buffers and ring command transport, 3) firmware parsing/loading, 4) TA lifecycles, 5) sysfs/debugfs update paths. The firmware descriptor parsers (`parse_sos_bin_descriptor`, `parse_ta_bin_descriptor`) are the key ABI readers for PSP-packaged binaries.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_psp.h`
- Purpose: PSP public definitions, per-TA context structures, firmware/ring/TMR constants, runtime DB schemas, and the function-pointer interface for ASIC-specific PSP backends.
- Important symbols: `struct psp_funcs` is the hardware abstraction surface; `struct psp_context` aggregates firmware blobs, BO-backed buffers, TA contexts, mutexes, flags, and upgrade state; `struct ta_context`/`ta_mem_context`/specialized XGMI/RAS contexts define TA session state.
- Configuration/constants: fixed buffer sizes (`PSP_FENCE_BUFFER_SIZE`, `PSP_CMD_BUFFER_SIZE`, `PSP_1_MEG`), TMR sizing/alignment, bootloader command IDs, ring types, register-program IDs, runtime DB offsets/cookies, and shared-memory sizes for each TA.
- Dependencies: TA interface headers (`ta_xgmi_if.h`, `ta_ras_if.h`, `ta_rap_if.h`, `ta_secureDisplay_if.h`), PSP gfx interface, AMDGPU core definitions.
- Integration role: this is the contract used by PSP backend implementations and all PSP consumers. The many `#define` wrappers centralize indirect calls into `psp->funcs`.
- Risks: struct layout stability matters because many files directly reach into nested TA/shared-buffer fields. The wrapper macros assume `psp->funcs` or `psp->ta_funcs` are set correctly; misuse becomes null dereference or wrong backend calls.
- Study notes: the header explains the runtime database format and memory-training state machine better than the `.c` file; those comments are useful when tracing boot-time training and SCPM/boot-config reads.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_psp_ta.c`
- Purpose: debugfs-only generic TA test interface, letting userspace load, invoke, and unload selected TAs through raw binary/shared-buffer payloads.
- Important symbols: `ta_if_load_debugfs_write()`, `ta_if_invoke_debugfs_write()`, `ta_if_unload_debugfs_write()` implement the protocol; `set_ta_context_funcs()` currently maps only `TA_TYPE_RAS`; `ras_ta_funcs` binds the generic interface to `psp_ras_*`.
- Configuration: compiled only under `CONFIG_DEBUG_FS`. Interface files are `ta_if/ta_load`, `ta_if/ta_invoke`, `ta_if/ta_unload`. Load input includes TA type, bin length, and binary; invoke input includes type, session id, command id, and shared buffer.
- Dependencies: PSP TA helpers from `amdgpu_psp.c`, user-copy helpers, debugfs, and the shared `psp->ras_context.mutex` during invoke.
- Integration role: developer/test tooling for TA bring-up rather than normal production flow. It reuses the existing embedded TA infrastructure but allows replacing the firmware payload at runtime for supported TA types.
- Risks: support is intentionally narrow (`is_ta_type_valid()` only accepts RAS). The code trusts user-supplied binary content and shared-buffer format; it is debugfs-gated but still sensitive. Shared-buffer locking is TA-specific and not generalized.
- Study notes: this file shows the host-side protocol expectations for TA sessions clearly, especially how `session_id`, shared memory, and command IDs are passed through PSP.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_psp_ta.h`
- Purpose: tiny header for debugfs TA helpers.
- Important symbols: `psp_fn_ta_initialize`, `psp_fn_ta_invoke`, `psp_fn_ta_terminate` macros dispatch through `psp->ta_funcs`; `amdgpu_ta_if_debugfs_init()` exposes the debugfs entry-point.
- Dependencies: relies on `set_ta_context_funcs()` having set `psp->ta_funcs` before the macros are used.
- Integration role: convenience layer used only by `amdgpu_psp_ta.c`.
- Risks/study notes: the comment is important; calling these macros without selecting a TA function table first would be invalid.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_rap.c`
- Purpose: debugfs test hook for RAP TA validation commands.
- Important symbols: `amdgpu_rap_debugfs_write()` accepts a small opcode string, powers up the device, disables GFXOFF, invokes `psp_rap_invoke()`, and logs success or detailed failure fields from `ta_rap_shared_memory`; `amdgpu_rap_debugfs_init()` creates `rap_test`.
- Configuration: only opcode `2` (`TA_CMD_RAP__VALIDATE_L0`) is supported. The file is debugfs-only and requires the RAP TA context to already be initialized.
- Dependencies: PM runtime, GFXOFF control, PSP RAP invoke path, debugfs, TA RAP shared-memory definitions.
- Integration role: ad hoc validation/diagnostic entry point for RAP policy checking.
- Risks: input handling is very narrow (`size == 2` assumption). The interface prints diagnostics to kernel logs rather than returning structured data. It also depends on RAP TA not supporting GFXOFF.
- Study notes: this file is a good example of how higher-level code prepares runtime state before invoking a TA that has power-state constraints.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_rap.h`
- Purpose: declaration header for RAP debugfs initialization.
- Important symbols: `amdgpu_rap_debugfs_init(struct amdgpu_device *adev)`.
- Dependencies: AMDGPU core types.
- Integration role: lets broader debugfs setup register the RAP test file when RAP TA is initialized.
- Risks/study notes: no policy here; all meaningful behavior is in `amdgpu_rap.c`.
