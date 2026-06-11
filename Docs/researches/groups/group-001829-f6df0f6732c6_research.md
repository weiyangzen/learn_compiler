## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_so.h`
- Purpose: shared declarations for vmwgfx “state object” and view tracking, including enum typing for shader/resource/render/depth/UA views and DX state objects.
- Important symbols: `enum vmw_view_type`, `enum vmw_so_type`, `union vmw_view_destroy`, `vmw_view_cmd_to_type()`, `vmw_so_cmd_to_type()`, and the `vmw_view_*` lifecycle APIs exported to `vmwgfx_so.c`.
- Dependencies/integration: tightly coupled to SVGA3D command IDs and cotable types (`SVGA_3D_CMD_*`, `SVGACOTableType`), plus vmwgfx resource/command-buffer managers; it is the type bridge used when parsing command streams into resource-manager operations.
- Risks/study notes: `vmw_view_cmd_to_type()` assumes a specific command-ID layout with special cases for UA and V2 depth-stencil; `union vmw_view_destroy` relies on all destroy payloads being a single `u32`-sized ID, with compile-time asserts mentioned but not shown here.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_stdu.c`
- Purpose: implements the Screen Target Display Unit path for vmwgfx KMS, covering CRTC/connector/encoder/plane setup, screen-target command emission, dirty tracking, and framebuffer-to-scanout update flows.
- Important symbols: `struct vmw_screen_target_display_unit`, `vmw_stdu_define_st()`, `vmw_stdu_bind_st()`, `vmw_stdu_update_st()`, `vmw_kms_stdu_readback()`, `vmw_kms_stdu_surface_dirty()`, `vmw_stdu_primary_plane_prepare_fb()`, `vmw_stdu_primary_plane_atomic_update()`, `vmw_kms_stdu_init_display()`.
- Dependencies/integration: depends on vmwgfx BO/surface/resource APIs, DRM atomic/KMS helpers, SVGA3D GB screen-target commands, vmw validation contexts, and VKMS hooks; it is the display-side consumer of guest-backed surfaces created elsewhere in vmwgfx.
- Risks/study notes: multiple update paths exist (`SAME_AS_DISPLAY`, `SEPARATE_SURFACE`, `SEPARATE_BO`) with different copy semantics; CPU blit paths depend on `cpp`/pitch math and damage merging; mode validation budgets memory with `GPU_TILE_SIZE` over-alignment, and lifecycle correctness depends on careful blank/update/destroy ordering around atomic disable/modeset.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_streamoutput.c`
- Purpose: command-buffer-managed DX stream-output resource support, including MOB attach/detach, cotable membership, lookup/add/remove, and commit-state transitions.
- Important symbols: `struct vmw_dx_streamoutput`, `vmw_dx_streamoutput_unscrub()`, `vmw_dx_streamoutput_scrub()`, `vmw_dx_streamoutput_bind()/unbind()`, `vmw_dx_streamoutput_commit_notify()`, `vmw_dx_streamoutput_add()/remove()/lookup()`, `vmw_dx_streamoutput_set_size()`.
- Dependencies/integration: uses vmwgfx resource core, command-buffer resource manager, cotables, binding mutex, TTM validate buffers, and `SVGA_3D_CMD_DX_BIND_STREAMOUTPUT`; integrates with context-owned cotable resources and execbuf fencing.
- Risks/study notes: `committed` and `cotable_head` jointly encode residency/attachment state; scrub/unscrub require `binding_mutex`; unbind assumes MOB placement and fences the BO after unbinding, so ordering bugs here would risk stale host bindings or unfenced memory reuse.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_surface.c`
- Purpose: main vmwgfx surface implementation for both legacy and guest-backed surfaces, including user IOCTL create/reference/destroy flows, surface command encoding, dirty tracking, coherent backups, and dumb-buffer creation on top of GB surfaces.
- Important symbols: `struct vmw_user_surface`, `struct vmw_surface_dirty`, `vmw_surface_define_ioctl()`, `vmw_gb_surface_define_internal()`, `vmw_gb_surface_reference_internal()`, `vmw_gb_surface_define()`, `vmw_gb_surface_create()/bind()/unbind()/destroy()`, `vmw_surface_dirty_*()`, `vmw_dumb_create()`.
- Dependencies/integration: central dependency hub for vmwgfx BO/resource code, cursor snooping, view cleanup (`vmwgfx_so.h`), binding scrub, TTM prime/base-object handling, SVGA3D surface ABI, and DRM dumb-buffer/GEM helpers.
- Risks/study notes: this file mixes UAPI validation, host command emission, backup-buffer management, and dirty-region math; key invariants are surface format/size validation, accurate `guest_memory_size`, correct resource ID lifetime, and proper cleanup of view/binding lists before GB destroy. The dirty tracker differentiates texture vs buffer surfaces and changes protocol depending on SM4 support (`DX_UPDATE_SUBRESOURCE` vs `UPDATE_GB_IMAGE`).

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_system_manager.c`
- Purpose: defines a trivial TTM resource manager for vmwgfx “system” placement.
- Important symbols: `vmw_sys_man_alloc()`, `vmw_sys_man_free()`, `vmw_sys_manager_func`, `vmw_sys_man_init()`, `vmw_sys_man_fini()`.
- Dependencies/integration: built on TTM resource-manager APIs and registered as `VMW_PL_SYSTEM`; complements other vmwgfx placement managers used by BO migration.
- Risks/study notes: allocation is minimal (`kzalloc` + `ttm_resource_init`), so most behavior is delegated to TTM. Teardown explicitly evicts all resources first; failures would likely surface as manager-registration or cleanup-order issues rather than local logic bugs.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_ttm_buffer.c`
- Purpose: vmwgfx TTM backend glue for BO placement, page population, DMA mapping, GMR/MOB binding, migration, and iterator helpers over mapped pages/scatterlists.
- Important symbols: `vmw_vram_placement`, `vmw_sys_placement`, `vmw_piter_start()`, `vmw_ttm_map_dma()/unmap_dma()`, `vmw_ttm_bind()/unbind()`, `vmw_ttm_tt_create()`, `vmw_move()`, `vmw_bo_driver`, `vmw_bo_create_and_populate()`.
- Dependencies/integration: depends on vmwgfx GMR/MOB helpers, DMA API, TTM pools/resource managers, and BO move-notify hooks; it is the low-level memory transport layer backing surface/resource bindings.
- Risks/study notes: correctness depends on `map_mode` (`vmw_dma_alloc_coherent`, `vmw_dma_map_populate`, `vmw_dma_map_bind`) and on not violating DMA cache-coherency assumptions called out in comments. `vmw_move()` has several fast paths for TT-backed/system memory and must keep BO/resource notifications, bind/unbind, and memcpy moves consistent.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_va.c`
- Purpose: exposes overlay stream resources as simple vmwgfx resources with user handles.
- Important symbols: `struct vmw_stream`, `vmw_stream_hw_destroy()`, `vmw_stream_init()`, `va_stream_func`, `vmw_stream_claim_ioctl()`, `vmw_stream_unref_ioctl()`, `vmw_user_stream_lookup()`.
- Dependencies/integration: depends on vmwgfx simple-resource framework plus overlay claim/unref helpers; it is a thin UAPI layer translating TTM object handles to actual overlay stream IDs.
- Risks/study notes: intentionally small surface area; most semantics live in the generic simple-resource helpers and overlay core. The important behavior is that user-visible handle and hardware `stream_id` differ, and lookup rewrites the caller’s ID to the real hardware stream.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_validation.c`
- Purpose: implements the per-submit validation pipeline for vmwgfx resources and BOs: duplicate merging, temporary allocator, reservation, BO validation, resource validation, backup-buffer switching, fencing, and rollback/commit.
- Important symbols: `struct vmw_validation_bo_node`, `struct vmw_validation_res_node`, `vmw_validation_mem_alloc()`, `vmw_validation_add_bo()`, `vmw_validation_add_resource()`, `vmw_validation_res_reserve()/unreserve()`, `vmw_validation_bo_validate()`, `vmw_validation_res_validate()`, `vmw_validation_prepare()/revert()/done()`.
- Dependencies/integration: sits between execbuf-style callers and vmwgfx BO/resource core, using TTM execbuf reservation helpers, optional hash tables from `sw_context`, and resource dirty/switch-backup APIs.
- Risks/study notes: ordering matters: reserve resources, reserve BOs, validate BOs, validate resources, then either back off or commit. Duplicate merging, `coherent_count`, and resource context ordering (`resource_ctx_list` before `resource_list`) are the key subtle parts.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_validation.h`
- Purpose: public interface and lightweight helpers for the vmwgfx validation subsystem.
- Important symbols: `VMW_RES_DIRTY_*` flags, `struct vmw_validation_context`, `DECLARE_VAL_CONTEXT`, `vmw_validation_has_bos()`, `vmw_validation_bo_reserve()`, `vmw_validation_bo_fence()`, `vmw_validation_align()`, and the exported prepare/done/revert/add APIs.
- Dependencies/integration: wraps TTM execbuf utilities and linux list/hashtable/ww-mutex types; every vmwgfx path that batches resources/BOs for submission uses this contract.
- Risks/study notes: `DECLARE_VAL_CONTEXT` sets up lists and duplicate-merging mode but not a hash table by itself; callers must understand when `merge_dups` without `sw_context` degrades to list scans.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_vkms.c`
- Purpose: virtual KMS support for vmwgfx, including synthetic vblank generation and CRC capture over screen-target surfaces.
- Important symbols: `vmw_vkms_init()/cleanup()`, `vmw_vkms_enable_vblank()/disable_vblank()`, `vmw_vkms_crtc_atomic_*()`, `vmw_vkms_set_crc_source()`, `vmw_vkms_set_crc_surface()`, `vmw_vkms_modeset_lock*()`, `crc_generate_worker()`, `vmw_vkms_vblank_simulate()`.
- Dependencies/integration: depends on vmwgfx surface/BO APIs, DRM vblank/CRC helpers, `guestinfo.vmwgfx.vkms_enable`, hrtimers, and an ordered workqueue; STDU flush code plugs CRC surface updates into this path.
- Risks/study notes: synchronization is intentionally lockless-ish via `atomic_lock` because modesets can sleep while vblank callbacks cannot; races between timer and worker are handled via `crc_pending`/frame ranges. `vmw_surface_sync()` forces readback completion before CRC computation, so fence/wait failures directly affect CRC validity.

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_vkms.h`
- Purpose: VKMS-facing declarations for vmwgfx.
- Important symbols: lifecycle (`vmw_vkms_init`, `vmw_vkms_cleanup`), lock helpers, vblank hooks, CRTC atomic hooks, CRC source APIs, and `vmw_vkms_set_crc_surface()`.
- Dependencies/integration: header for vmwgfx KMS/STDU code to call into the VKMS implementation.
- Risks/study notes: the API surface shows VKMS is optional and split across global init and per-CRTC hooks; call ordering matters, especially around modeset lock and CRC surface replacement.

## `sources/bpf-next/drivers/gpu/drm/xe/Kconfig`
- Purpose: top-level build/config entry points for the Intel Xe DRM driver, its display path, GPU SVM, DP tunnel support, force-probe behavior, and debug/profile submenus.
- Important symbols/configuration: `DRM_XE`, `DRM_XE_DISPLAY`, `DRM_XE_DP_TUNNEL`, `DRM_XE_GPUSVM`, `DRM_XE_PAGEMAP`, `DRM_XE_FORCE_PROBE`, plus included `Kconfig.debug` and `Kconfig.profile`.
- Dependencies/integration: declares a large set of hard dependencies/selects across DRM, ACPI, TTM, scheduler, display helpers, and optional subsystems; this file is the feature gate for most of the `xe/` tree.
- Risks/study notes: `PAGE_SIZE_4KB || COMPILE_TEST || BROKEN` is a strong platform constraint; `DRM_XE_DISPLAY` depends on `DRM_XE=m`, so display support is only exposed for modular xe builds in this config fragment.

## `sources/bpf-next/drivers/gpu/drm/xe/Kconfig.debug`
- Purpose: debug/developer-focused Kconfig controls for xe warnings, runtime debugging, SR-IOV diagnostics, memirq/memory debug, KUnit tests, GuC debug, and userptr invalidation fault injection.
- Important symbols/configuration: `DRM_XE_WERROR`, `DRM_XE_DEBUG`, `DRM_XE_DEBUG_VM`, `DRM_XE_DEBUG_SRIOV`, `DRM_XE_DEBUG_MEMIRQ`, `DRM_XE_DEBUG_MEM`, `DRM_XE_KUNIT_TEST`, `DRM_XE_DEBUG_GUC`, `DRM_XE_USERPTR_INVAL_INJECT`.
- Dependencies/integration: mostly guarded by `EXPERT`, `!COMPILE_TEST`, `DEBUG_FS`, `KUNIT`, or `DRM_GPUSVM`; these flags shape build flags and optional test/debug objects in the Makefile.
- Risks/study notes: indentation is mixed but syntactically Kconfig-style. Several options are intentionally hidden from broad configs to avoid breaking CI or enabling expensive debug behavior by default.

## `sources/bpf-next/drivers/gpu/drm/xe/Makefile`
- Purpose: builds the xe driver, generated workaround sources, optional display/test/debug object sets, and header self-tests.
- Important symbols/configuration: `subdir-ccflags-*`, generator rules for `xe_wa_oob` and `xe_device_wa_oob`, the large `xe-y` object lists, conditional `xe-$(CONFIG_...)` additions, display shared-object rule from i915 sources, `obj-$(CONFIG_DRM_XE) += xe.o`, and `.hdrtest` generation.
- Dependencies/integration: ties Kconfig options to object inclusion, imports display code from i915 via compatibility headers, and ensures generated headers are prerequisites for all xe objects.
- Risks/study notes: generated-source rules are part of the ABI/build contract for workaround tables; display support reuses i915 source files directly, so config/include drift between trees is a likely maintenance hotspot. Header self-tests are only enabled with `CONFIG_DRM_XE_WERROR`.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/gsc_command_header_abi.h`
- Purpose: defines the packed top-level GSC/HECI message header used by xe firmware-facing command protocols.
- Important symbols: `struct intel_gsc_mtl_header`, `GSC_HECI_VALIDITY_MARKER`, `MTL_GSC_HEADER_VERSION`, `GSC_OUTFLAG_MSG_PENDING`, `GSC_INFLAG_MSG_CLEANUP`.
- Dependencies/integration: ABI-only header using `linux/types.h`; consumed by GSC command code needing exact wire layout and bit semantics.
- Risks/study notes: `message_size` only uses lower 20 bits and `flags` multiplexes status/extension/cleanup bits, so callers must mask carefully. `__packed` is required ABI behavior.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/gsc_mkhi_commands_abi.h`
- Purpose: ABI definitions for MKHI-over-GSC messages, specifically the graphics service compatibility-version query.
- Important symbols: `HECI_MEADDRESS_MKHI`, `struct gsc_mkhi_header`, `MKHI_GROUP_ID_GFX_SRV`, `MKHI_GFX_SRV_GET_HOST_COMPATIBILITY_VERSION`, `gsc_get_compatibility_version_in/out`.
- Dependencies/integration: plain UAPI-like firmware ABI structs layered under the generic GSC header.
- Risks/study notes: very narrow command coverage in this file; result handling depends on `gsc_mkhi_header.result` and the returned version tuple fields.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/gsc_proxy_commands_abi.h`
- Purpose: ABI for GSC proxy messaging, including header format, address constants, and proxy message types.
- Important symbols: `HECI_MEADDRESS_PROXY`, `struct xe_gsc_proxy_header`, `GSC_PROXY_TYPE`, `GSC_PROXY_PAYLOAD_LENGTH`, `GSC_PROXY_ADDRESSING_*`, `enum xe_gsc_proxy_type`.
- Dependencies/integration: firmware transport contract for KMD/GSC/CSME proxy exchanges.
- Risks/study notes: the header packs message type and payload length into one `u32`, so field extraction must use masks correctly; addressing values are opaque ABI constants, not derived enums.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/gsc_pxp_commands_abi.h`
- Purpose: ABI definitions for PXP-over-GSC commands such as HuC auth, session creation, and stream-key invalidation.
- Important symbols: `HECI_MEADDRESS_PXP`, `PXP_APIVER()`, `PXP_MAX_PACKET_SIZE`, `enum pxp_status`, `struct pxp_cmd_header`, `PXP43_CMDID_*`, `pxp43_*_in/out`.
- Dependencies/integration: depends only on sizes/types headers but encodes firmware protocol contracts used by xe PXP/GSC code.
- Risks/study notes: `pxp_cmd_header` reuses one union field as either input `stream_id` or output `status`; the bitfield comments/macros describe session metadata packed into that same word, so request/response interpretation must stay version-specific.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_actions_abi.h`
- Purpose: GuC action ID and message-format ABI catalog, covering both documented modern HXG actions and a large legacy action enum used across xe GuC integration.
- Important symbols: `GUC_ACTION_HOST2GUC_SELF_CFG`, `GUC_ACTION_HOST2GUC_CONTROL_CTB`, related request/response field macros, `enum xe_guc_action`, TLB invalidation enums/macros, report/preempt/sleep-state enums, and G2G registration masks.
- Dependencies/integration: macro-heavy ABI header expected to pair with GuC HXG definitions from other headers; it is a central constant source for xe GuC submission/control code.
- Risks/study notes: mixed “documented” and “legacy definitions” make it easy to blur protocol generations; many macros depend on other HXG macros not shown here, so study this alongside the GuC transport headers.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_actions_slpc_abi.h`
- Purpose: ABI for GuC SLPC shared memory layout and host-to-GuC SLPC/PC power-control actions.
- Important symbols: `SLPC_*` size/layout macros, enums for task/global state/parameters/events/power profiles, `struct slpc_task_state_data`, `struct slpc_shared_data_header`, `struct slpc_override_params`, `struct slpc_shared_data`, `GUC_ACTION_HOST2GUC_PC_SLPC_REQUEST`, `GUC_ACTION_HOST2GUC_SETUP_PC_GUCRC`.
- Dependencies/integration: pure firmware ABI header for SLPC and power-control messaging; consumed by xe GuC power-management code.
- Risks/study notes: the shared-data layout is cacheline/page-size sensitive and explicitly packed; override-parameter sizing math is nontrivial and should be validated carefully. One macro appears suspiciously named as `HOST2GUC_PC_SLPC_REQUEST_REQUEST_MSG_MIN_LEN` inside `HOST2GUC_PC_SLPC_REQUEST_MSG_MAX_LEN`, which is worth checking against the rest of the tree.
