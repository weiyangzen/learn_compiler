## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_fw.c`
- Purpose: implements the full GuC/HuC/GSC firmware lifecycle for i915 GT uC support: platform-based blob selection, user override handling, firmware fetch/validation, GEM object creation, GGTT binding, DMA upload, RSA extraction, cleanup, and debug dumping.
- Important symbols/config: firmware selection tables built from `INTEL_GUC_FIRMWARE_DEFS`, `INTEL_HUC_FIRMWARE_DEFS`, `INTEL_GSC_FIRMWARE_DEFS`; `uc_fw_blob`/`uc_fw_platform_requirement`; lifecycle entrypoints `intel_uc_fw_init_early`, `intel_uc_fw_fetch`, `intel_uc_fw_init`, `intel_uc_fw_upload`, `intel_uc_fw_fini`; special cases include ADL-N remap to ADL-S and MTL HuC/GuC compatibility checks.
- Dependencies/integration: consumes `struct intel_uc_fw` from `intel_uc_fw.h`, CSS layout from `intel_uc_fw_abi.h`, GSC/HuC manifest parsers, Linux firmware loader, GEM shmem/LMEM allocators, GGTT VM insertion, forcewake/MMIO DMA registers, and GT logging/helpers. It is the bridge between firmware files on disk and executable uC images in WOPCM/GGTT.
- Risks/study notes: ordering of blob tables is critical and runtime-validated; fallback search mutates `file_selected.path` state across retries; GSC-managed binaries may still carry embedded CSS headers at `dma_start_offset`; GGTT placement assumes fixed reserved slices per FW type and per media GT; RSA handling has a split path when hardware cannot read the signature from the main firmware placement.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_fw.h`
- Purpose: public interface and state model for i915 uC firmware handling.
- Important symbols/config: `enum intel_uc_fw_status` encodes the state machine shown in the header comment; `enum intel_uc_fw_type` distinguishes GuC/HuC/GSC; `struct intel_uc_fw` carries selected/wanted file info, GEM object, GGTT mapping state, RSA metadata, DMA offset, and GSC-header flag; `INTEL_UC_RSVD_GGTT_PER_FW` statically reserves 2 MiB per firmware.
- Dependencies/integration: includes ABI header for `struct uc_css_header`, device info, GEM, and VMA types; inline helpers such as `intel_uc_fw_is_available()`/`intel_uc_fw_is_loaded()` are used by the `.c` implementation and likely wider uC code.
- Risks/study notes: status helpers BUG if called before early init; `status` is intentionally exposed as const through a union to discourage accidental writes; upload size excludes RSA/modulus/exponent and only covers CSS header plus uCode.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_uc_fw_abi.h`
- Purpose: defines the firmware CSS header layout that the driver parses for DMA-loaded GuC/HuC images.
- Important symbols/config: `struct uc_css_header` documents header/uCode/RSA/modulus/exponent layout and carries size fields in dwords, timestamps, version fields, `vf_version`, optional `private_data_size`, and `header_info`; `static_assert(sizeof(struct uc_css_header) == 128)` fixes binary ABI size.
- Dependencies/integration: used by firmware validation/parsing in `intel_uc_fw.c`; version bitfields like `CSS_SW_VERSION_UC_MAJOR` are decoded with `FIELD_GET`.
- Risks/study notes: comments explicitly allow truncated blobs without modulus/exponent; from DG2 onward GSC-managed HuC uses a different outer format, so this ABI only covers the CSS portion that may still appear inside those binaries.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/selftest_guc.c`
- Purpose: live selftests for GuC submission behavior: CTB scrubbing after dropped G2H messages, guc_id stealing after exhaustion, and fast async error responses.
- Important symbols/config: helpers `request_add_spin()` and `nop_user_request()`; tests `intel_guc_scrub_ctbs`, `intel_guc_steal_guc_ids`, `intel_guc_fast_request`; exported runner `intel_guc_live_selftests()`.
- Dependencies/integration: relies on runtime PM, `igt_spinner`, request/context creation, `intel_gt_handle_error`, `intel_guc_send_nb`, and `intel_gt_live_subtests`; only runs when GT is not wedged and GuC submission is enabled.
- Risks/study notes: heavily timing-sensitive (`HZ`, `msleep(500)`, `FAST_RESPONSE_TIMEOUT_MS`); intentionally toggles fault-injection style fields on contexts (`drop_schedule_enable`, etc.); the guc_id test temporarily forces `num_guc_ids = 512`, so it validates stealing logic rather than production-scale exhaustion.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/selftest_guc_hangcheck.c`
- Purpose: verifies that a GuC reset while a spinner is active causes the heartbeat/reset path to recover and accept later work.
- Important symbols/config: `intel_hang_guc()` drives the scenario; `BEAT_INTERVAL` shortens heartbeat to 100 ms; `nop_request()` submits a post-recovery smoke test.
- Dependencies/integration: uses `igt_spinner`, engine heartbeat control, `intel_reset_guc()`, `GUC_STATUS`/`GS_MIA_IN_RESET`, reset counters, and live subtest wrapper `intel_guc_hang_check()`.
- Risks/study notes: depends on reset-capable hardware and accurate reset-count observation; the test mutates engine heartbeat interval and must restore it; failure paths try to preserve cleanup but still rely on runtime PM and spinner teardown order.

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/selftest_guc_multi_lrc.c`
- Purpose: tests GuC submission with parallel/multi-LRC parent contexts across engine classes.
- Important symbols/config: `multi_lrc_create_parent()` groups sibling engines of one class; `multi_lrc_nop_request()` creates parent plus child requests and marks the final child with `I915_FENCE_FLAG_SUBMIT_PARALLEL`; runner is `intel_guc_multi_lrc_live_selftests()`.
- Dependencies/integration: uses engine enumeration, parallel context creation APIs, request submission/waiting, and GT idling checks; skips compute/render classes due to unsupported breadcrumb handshake.
- Risks/study notes: `logical_sort()` assumes logical masks can totally order sibling engines; test only covers basic submission/idle behavior, not deeper ordering/failure cases of parallel contexts.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/Makefile`
- Purpose: build manifest for the GVT/kvmgt virtualization subset under `CONFIG_DRM_I915_GVT`.
- Important symbols/config: `kvmgt-$(CONFIG_DRM_I915_GVT) += ...` lists all GVT objects, including resource management, MMIO/config emulation, scheduler, display, dma-buf export, firmware, and tracing pieces.
- Dependencies/integration: ties the subsystem into Kbuild and shows that this directory builds as a cohesive virtualization component rather than isolated helpers.
- Risks/study notes: file ordering reflects linkage composition only; no per-file conditional granularity is visible here.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/aperture_gm.c`
- Purpose: allocates and frees per-vGPU GGTT aperture/hidden GM space plus host fence registers, and tracks quota accounting.
- Important symbols/config: `alloc_gm()`, `alloc_vgpu_gm()`, `alloc_vgpu_fence()`, `intel_vgpu_write_fence()`, `intel_vgpu_alloc_resource()`, `intel_vgpu_free_resource()`; low GM uses `PIN_MAPPABLE`, high GM uses `PIN_HIGH`.
- Dependencies/integration: uses GVT resource/accounting fields, GGTT VM insertion under `ggtt->vm.mutex`, runtime PM/MMIO access wrappers, and fence reservation helpers. It is the resource backend for vGPU creation/reset/destruction.
- Risks/study notes: resource checks are based on requested sizes/fence counts before alignment and actual GGTT insertion; fence clear/write paths require wakelock discipline; cleanup order matters because partially allocated low/high GM and fences are freed on different paths.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/cfg_space.c`
- Purpose: emulates virtual PCI configuration space for a vGPU, including read/write filtering, BAR sizing/programming, power-state observation, and opregion hooks.
- Important symbols/config: writable bitmap `pci_cfg_space_rw_bmp`; core helpers `vgpu_pci_cfg_mem_write()`, `intel_vgpu_emulate_cfg_read()`, `intel_vgpu_emulate_cfg_write()`, `intel_vgpu_init_cfg_space()`, `intel_vgpu_reset_cfg_space()`; BAR tracking toggles `tracked` state for aperture mapping and GTT/MMIO trapping.
- Dependencies/integration: depends on `gvt.h`, host PCI resource sizing, opregion emulation handlers, and config-space constants from `intel_pci_config.h`. It forms the guest-visible PCI identity/control surface.
- Risks/study notes: only standard config bytes in the bitmap get RW/RW1C behavior; BAR writes must be 4-byte aligned; PMCSR handling just notices D3hot and marks `d3_entered`; class-code rewrite for non-primary VGA is explicit during init.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/cmd_parser.c`
- Purpose: command scanner/shadower for guest ring buffers, batch buffers, WA contexts, and engine contexts; enforces a per-command whitelist, audits guest addresses, patches unsafe operations, and synthesizes some display/event behavior.
- Important symbols/config: large `cmd_info[]` table indexed via hashed opcode lookup; `parser_exec_state`; entrypoints `intel_gvt_scan_and_shadow_ringbuffer()`, `intel_gvt_scan_and_shadow_wa_ctx()`, `intel_gvt_scan_engine_context()`, `intel_gvt_update_reg_whitelist()`; command handlers for LRI/LRM/LRR/SRM, `PIPE_CONTROL`, `MI_BATCH_BUFFER_START/END`, `MI_DISPLAY_FLIP`, `MI_FLUSH_DW`, and address auditing.
- Dependencies/integration: pulls in engine/ring/LRC/GTT/MMIO/display register headers, workload shadow buffers, GGTT/PPGTT translation, tracepoints, and vGPU MMIO metadata. It sits on the security boundary between guest command streams and host GPU execution.
- Risks/study notes: this is highly device-specific and stateful code with many implicit invariants; unknown or explicitly forbidden commands return health-significant errors (`-EBADRQC`, `-EFAULT`, `-EPERM`); batch shadowing copies guest memory into shmem GEM objects and reuses original GMAs for interpretation; `display_helpers.h` is used because some register macros expect pipe semantics; several commands are allowed with no handler, so coverage comes from table curation as much as from logic.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/cmd_parser.h`
- Purpose: public header for initializing/cleaning the GVT command parser and invoking ring/context scanning APIs.
- Important symbols/config: `GVT_CMD_HASH_BITS`; prototypes for parser init/cleanup and scan/shadow entrypoints.
- Dependencies/integration: forward-declares `intel_gvt`, `intel_vgpu`, workload, and WA-context types; consumed by GVT submission code that needs parser services.
- Risks/study notes: header exposes only coarse entrypoints; all policy/detail lives in `cmd_parser.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/debug.h`
- Purpose: centralizes GVT logging macros.
- Important symbols/config: `gvt_err`, `gvt_vgpu_err`, and subsystem-scoped debug macros like `gvt_dbg_mmio`, `gvt_dbg_cmd`, `gvt_dbg_sched`.
- Dependencies/integration: wraps kernel `pr_err`/`pr_debug`; `gvt_vgpu_err` assumes a local `vgpu` pointer name in scope.
- Risks/study notes: macro style is simple but context-dependent; the `vgpu` identifier capture is convenient and fragile if reused outside expected call sites.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/debugfs.c`
- Purpose: exposes GVT/vGPU debugfs nodes for MMIO diffing, non-privileged batch-buffer scan control, status reporting, and tracked-MMIO counts.
- Important symbols/config: `vgpu_mmio_diff_show()`, `vgpu_scan_nonprivbb_{get,set}`, `vgpu_status_get`, `intel_gvt_debugfs_add_vgpu()`, `intel_gvt_debugfs_init()`.
- Dependencies/integration: uses debugfs, seq_file, tracked-MMIO iteration, runtime MMIO access wrappers, scheduler lock, and vGPU status bits. It provides operator visibility and runtime tuning hooks.
- Risks/study notes: `scan_nonprivbb` and `status` use `debugfs_create_file_unsafe`; MMIO diff allocates list nodes under `GFP_ATOMIC` while walking tracked registers; diff output sorts offsets before printing.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/display.c`
- Purpose: emulates a virtual display/monitor for vGPU guests, including EDID/DPCD presentation, platform-specific display register state, hotplug events, and vblank timers.
- Important symbols/config: hardcoded EDID tables for `1024x768` and `1920x1200`; fixed DP 1.2-style DPCD header; `setup_virtual_dp_monitor()`, `emulate_monitor_status_change()`, `vgpu_update_vblank_emulation()`, `intel_vgpu_emulate_vblank()`, `intel_vgpu_emulate_hotplug()`, `intel_vgpu_init_display()`.
- Dependencies/integration: touches many display registers/macros, `display_helpers.h`, hrtimers, virtual IRQ/event injection, and per-port vGPU display state. It is the guest-facing display model for GVT.
- Risks/study notes: register programming is heavily platform-special-cased and assumes a narrow virtual topology (notably comments about one enabled pipe/transcoder); timing is derived from a fixed refresh rate unless guest updates it; cleanup/init choose only one default virtual DP port depending on platform.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/display.h`
- Purpose: shared display-emulation data structures and helpers for GVT.
- Important symbols/config: `struct intel_vgpu_port`, `struct intel_vgpu_dpcd_data`, `struct intel_vgpu_vblank_timer`; port/EDID helper macros; EDID enum and resolution helpers; exported display emulation APIs.
- Dependencies/integration: consumed by `display.c` and likely by other GVT display/I2C/opregion paths.
- Risks/study notes: the header encodes a small fixed monitor model (`GVT_EDID_NUM == 2`, `DPCD_SIZE == 0x700`); `vrefresh_k` uses x1000 scaling for fractional refresh support.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/display_helpers.h`
- Purpose: adapter macros around newer display helper APIs used by the older GVT code.
- Important symbols/config: `DISPLAY_MMIO_BASE`, `INTEL_DISPLAY_DEVICE_PIPE_OFFSET`, `INTEL_DISPLAY_DEVICE_TRANS_OFFSET`, `INTEL_DISPLAY_DEVICE_CURSOR_OFFSET`, and `gvt_for_each_pipe`.
- Dependencies/integration: includes `display/intel_gvt_api.h`; lets GVT continue using familiar register macros while routing through display-device helper functions.
- Risks/study notes: the `#FIXME` is significant: some GVT call sites pass a transcoder where `TRANSCONF()` is pipe-based, and the current cast relies on `TRANSCODER_A..D` matching `PIPE_A..D`; `TRANSCODER_EDP` remains a known exception.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/dmabuf.c`
- Purpose: exposes guest primary/cursor framebuffers as dma-bufs by creating proxy GEM objects backed by guest GGTT pages.
- Important symbols/config: proxy GEM ops `intel_vgpu_gem_ops`; page population via `vgpu_gem_get_pages()` reading GGTT PTEs; framebuffer discovery in `vgpu_get_plane_info()`; external APIs `intel_vgpu_query_plane()`, `intel_vgpu_get_dmabuf()`, `intel_vgpu_dmabuf_cleanup()`.
- Dependencies/integration: uses VFIO gfx plane ABI, dma-buf export, i915 GEM prime helpers, guest DMA pin/unmap helpers, display plane decoders, and per-vGPU idr/list bookkeeping. It is the display-sharing path for mediated device consumers.
- Risks/study notes: lifetime management is delicate (`kref`, `initref`, dma-buf release callback, orphan cleanup); guest pages are pinned/unmapped per sg entry; only primary and cursor planes are handled here; framebuffer validity requires page alignment and GGTT range checks before export.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/dmabuf.h`
- Purpose: declarations for GVT dma-buf export objects and public APIs.
- Important symbols/config: `struct intel_vgpu_fb_info` captures plane geometry/format/location; `struct intel_vgpu_dmabuf_obj` carries vGPU ownership, object id, kref, initial reference flag, and list linkage.
- Dependencies/integration: shared by `dmabuf.c` and any caller invoking plane query/get-dmabuf flows.
- Risks/study notes: `intel_vgpu_fb_info` embeds a back-pointer to its owning `intel_vgpu_dmabuf_obj`, so callers must respect the lifetime rules implemented in `dmabuf.c`.
