## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_actions_sriov_abi.h`
Defines the SR-IOV-specific GuC action ABI: PF/VF relay transport, VF state/adverse-event notifications, version matching, VGT/VF config updates, VF control, reset, migration save/restore, and resource-fixup signaling. Important symbols are the `XE_GUC_ACTION_*`/`GUC_ACTION_*` opcodes plus per-message length/field masks such as `VF2GUC_MATCH_VERSION_*`, `PF2GUC_UPDATE_VF_CFG_*`, and relay bounds derived from `GUC_RELAY_MSG_MAX_LEN`; it depends on `guc_communication_ctb_abi.h` for HXG/CTB field definitions and is the main contract between host drivers and GuC for SR-IOV lifecycle/configuration. Risks/study notes: several request macros use `EVENT_MSG_*` aliases despite comments saying request/CTB request, so treat names carefully; `GUC_PF_NOTIFY_VF_ENABLE` and `GUC_PF_NOTIFY_VF_FLR` both equal `1u`, implying event meaning is disambiguated by `VFID`; `RESFIX_START/DONE` semantics changed at compatibility `1.27.0`, so version-sensitive callers matter.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_capture_abi.h`
Describes GuC register-capture and error-state dump layouts shared between host and firmware. Key pieces are list/type/class enums, packed MMIO descriptor structs (`guc_mmio_reg`, `guc_mmio_reg_set`), capture-list headers, and runtime dump formats (`guc_state_capture_t`, `guc_state_capture_group_t`) with `GENMASK`-encoded metadata fields; it depends on `<linux/types.h>` and standard kernel bit macros. Integration role is binary layout definition for ADS registration and log/state-capture parsing; risks are packed/flexible-array ABI stability and the SR-IOV `owner/VFID` interpretation embedded in headers.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_communication_ctb_abi.h`
Defines CTB descriptor and CTB message framing for host↔GuC communication over circular transport buffers. Important symbols are `struct guc_ct_buffer_desc`, CTB status bits, header masks like `GUC_CTB_MSG_0_*`, and HXG embedding limits such as `GUC_CTB_MAX_DWORDS`; it depends on `guc_messages_abi.h` for generic HXG semantics and uses `static_assert` to lock descriptor size to 64 bytes. This is the transport layer beneath many higher-level action ABIs; study wrap/overflow semantics and the separation of sender-owned `tail` vs receiver-owned `head`.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_communication_mmio_abi.h`
Documents the alternate MMIO scratch-register transport used mostly during early init before CTB is established. The only concrete symbol is `GUC_MAX_MMIO_MSG_LEN`, with comments specifying up to four dwords and HXG embedding. Integration-wise it is the bootstrap path for GuC requests; risk is that maximum payload is much smaller than CTB, so action selection must respect transport constraints.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_errors_abi.h`
Enumerates GuC response/error codes plus load-status and BootROM status codes. Important enums are `xe_guc_response`, `xe_guc_load_status`, and `xe_bootrom_load_status`; this file is pure constant definition with no direct includes. Its role is decoding firmware failures and boot/load state in logs or response handlers; main risk is treating these as stable errno-like values when they are firmware ABI values with subsystem-specific meaning.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_klvs_abi.h`
Defines generic KLV wire format plus the keyspace for global config, self-config, opt-in features, scheduling policy, VGT policy, VF configuration, and workaround KLVs. Important symbols are `GUC_KLV_0_KEY/LEN`, many `*_KEY`/`*_LEN` pairs, scheduler-group bounds from `guc_scheduler_abi.h`, and value limits like `GUC_KLV_VF_CFG_EXEC_QUANTUM_MAX_VALUE`; it depends on `<linux/types.h>` and `abi/guc_scheduler_abi.h`. Integration role is the payload schema for several `HOST2GUC`/SR-IOV config actions; study notes: payload lengths vary between scalar, 64-bit, zero-length, and variable-length arrays, and some comments describe version/platform gating not encoded in macros.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_lfd_abi.h`
Defines the GuC Log File Descriptor stream/file format introduced for exported log artifacts. Key elements are format version constants, typed LFD ranges in `enum guc_lfd_type`, OS IDs, generic block header `struct guc_lfd_data`, specialized payload structs, and `struct guc_lfd_file_header`; it depends on `guc_lic_abi.h` for overlapping log metadata vocabulary. Integration role is offline/on-disk log serialization rather than live MMIO/CTB messaging; risks are packed flexible-array parsing and needing to validate type ranges, `data_count`, and version fields before consuming blobs.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_lic_abi.h`
Defines the in-memory Log Init Config structure populated by GuC at log init. Important symbols are `enum guc_lic_type`, `GUC_LIC_MAGIC`, version masks/constants, and `struct guc_lic` with counted flexible-array `data`; it only depends on `<linux/types.h>`. Integration role is providing typed startup metadata inside the log buffer allocation; study notes: consumers must KLV-parse `data[]` and gate on `magic/version` rather than assuming layout.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_log_abi.h`
Specifies the in-memory GuC log buffer layout and per-buffer state coordination between firmware and host. The key data structure is `struct guc_log_buffer_state` with read/write/sample pointers, wrap offset, and flags like `GUC_LOG_BUFFER_STATE_FLUSH_TO_FILE`; it depends on `<linux/types.h>`. Integration role is host-side log draining/ack logic for event, crash-dump, and state-capture buffers; risk is overflow/loss if the host mishandles half-buffer flush protocol or ignores wrap semantics.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_messages_abi.h`
Defines the generic HXG message model used by both CTB and MMIO transports. Important symbols are header masks for origin/type/aux, type constants (`REQUEST`, `EVENT`, `FAST_REQUEST`, `BUSY`, `RETRY`, `FAILURE`, `RESPONSE_SUCCESS`), and per-kind field macros like `GUC_HXG_REQUEST_MSG_0_ACTION`; it has no extra includes. This is the base ABI all higher-level GuC action headers build on; study the distinction between synchronous request/response and asynchronous fast-request/event because many later files encode semantics only by type choice.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_relay_actions_abi.h`
Defines the VF↔PF relay message payload ABI that rides inside GuC SR-IOV relay actions. Important symbols are version bounds, `GUC_RELAY_ACTION_VF2PF_HANDSHAKE`, `GUC_RELAY_ACTION_VF2PF_QUERY_RUNTIME`, response sizing/count limits, and debug-only selftest opcodes; it depends on `abi/guc_relay_communication_abi.h`. Integration role is the driver-to-driver protocol above GuC transport; risks are version negotiation being mandatory before other messages, variable-length runtime-query responses, and the debug opcode range being explicitly unstable.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_relay_communication_abi.h`
Defines the relay transport model and max relay message size, tying VF/PF messaging to the underlying GuC SR-IOV actions and CTB limits. Key symbols are `GUC_RELAY_MSG_MIN_LEN/MAX_LEN`, the static assertion comparing PF/VF relay wrapper sizes, and relay error codes aligned loosely with errno values; it depends on `guc_actions_sriov_abi.h`, `guc_communication_ctb_abi.h`, and `guc_messages_abi.h`. Its integration role is as the transport contract and size/error boundary for `guc_relay_actions_abi.h`; main study note is that message size is constrained indirectly by embedded CTB action overhead, not just raw CTB capacity.

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_scheduler_abi.h`
Provides shared scheduler-facing constants for engine classes, priorities, context-registration flags, scheduler-group limits, and `struct guc_sched_group`. Important symbols include `GUC_*_CLASS`, `GUC_MAX_ENGINE_CLASSES`, `GUC_CLIENT_PRIORITY_*`, `GUC_CONTEXT_*`, and `GUC_MAX_SCHED_GROUPS`; it depends only on `<linux/types.h>`. Integration role is common vocabulary reused by scheduler and KLV ABIs; risk is that many arrays are sized to `16` classes even though only a smaller subset is currently named.

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/i915_config.h`
Minimal compatibility shim exposing `i915_fence_timeout()` for xe-side i915-derived code. It depends on `<linux/sched.h>` and returns `MAX_SCHEDULE_TIMEOUT` unconditionally. Integration role is keeping shared display code building without importing full i915 config behavior; risk is semantic drift if i915’s timeout policy changes.

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/i915_gtt_view_types.h`
Compatibility wrapper that includes the upstream i915 GTT view type definitions and then marks `I915_GTT_VIEW_PARTIAL`. The comment says partial view is not supported in xe and should fail build if used. Integration role is compile-time guardrail for shared code; risk is that the macro name alone is a blunt mechanism, so callsites must actually trigger a failure when partial views appear.

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/i915_reg_defs.h`
Thin passthrough include to i915 register-definition headers. It has no local symbols and exists to satisfy shared code include paths. Risk is entirely ABI drift with upstream i915 header contents.

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/intel_clock_gating.h`
Another pure passthrough wrapper into i915 display clock-gating definitions. Its role is source compatibility for shared display code. Risk is low here but upstream header churn can silently affect xe.

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/intel_mchbar_regs.h`
Passthrough include for i915 MCHBAR register definitions. It serves build compatibility only. Study note: any real semantics live in the included i915 header, not here.

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/intel_pci_config.h`
Passthrough include for i915 PCI config helpers/definitions. Its integration role is to let shared display code compile against xe. Risks are limited to external header evolution.

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/intel_step.h`
Maps `intel_step` to xe’s `xe_step` type via `xe_step_types.h`. This is a naming bridge for reused display code. Risk is mostly semantic: it assumes the xe step type is layout/behavior-compatible with what shared code expects.

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/intel_uncore.h`
Implements a substantial i915-uncore compatibility layer on top of xe MMIO accessors. Important symbols are `to_intel_uncore()`, `__compat_uncore_to_mmio()`, read/write helpers for 8/16/32/64-bit access, RMW helpers, and a stubbed `intel_uncore_arm_unclaimed_mmio_detection()` returning `false`; dependencies are xe device/mmio headers plus i915 register definitions. Integration role is enabling reused display/i915-style MMIO code to operate on xe root-tile MMIO; risks include root-tile-only assumptions, silent loss of unclaimed-MMIO detection, and the 64-bit read loop only retrying twice.

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/intel_uncore_trace.h`
Defines `trace_i915_reg_rw(...)` as a no-op. It removes tracing dependencies from reused code. Risk is observability loss during MMIO debugging.

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/vlv_iosf_sb.h`
Provides stubbed Valleyview IOSF sideband APIs and enum values. All helper functions are empty or return zero, making this effectively a compile-only compatibility layer; it depends on `vlv_iosf_sb_reg.h`. Integration role is satisfying code paths that may compile on xe but should not functionally use VLV IOSF; risk is that accidental runtime use will silently do nothing or report success-like values.

## `sources/bpf-next/drivers/gpu/drm/xe/compat-i915-headers/vlv_iosf_sb_reg.h`
Passthrough include of i915 Valleyview IOSF sideband register definitions. It is support scaffolding for the stub API header. No local runtime semantics.

## `sources/bpf-next/drivers/gpu/drm/xe/display/intel_fbdev_fb.c`
Implements fbdev framebuffer BO policy, creation/destruction, and `fb_info` population for xe. Important behavior includes page-size pitch alignment, stolen-memory preference policy (`intel_fbdev_fb_prefer_stolen()`), BO creation via `xe_bo_create_pin_map_novm()`, and `smem_start` derivation from stolen offsets or BAR2 plus GGTT address; it depends on xe BO/stolen manager/WA infrastructure. Integration role is the legacy fbdev fallback path; visible risk is the FIXME about over-aligned stride and pin-count underflow if changed, plus the fallback to “fictional” `smem_start=0` for system memory BOs.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display.c`
Main display integration layer between xe core and shared Intel display code. It wires probe/defer hooks, early/full init and teardown, registration, IRQ dispatch, suspend/resume/runtime PM, D3cold handling, and parent-interface setup (`xe_display_bo_interface`, `xe_display_pcode_interface`, etc.); dependencies are extensive across DRM, intel display modules, xe display helpers, IRQ regs, and platform helpers. Integration role is orchestration rather than hardware programming; study notes: nearly every path is gated by `xe->info.probe_display`, cleanup ordering is carefully staged, and there are implicit root-device assumptions like `has_auxccs()` returning true only for `XE_ALDERLAKE_P`.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display.h`
Public declaration header for the xe display integration layer, with real prototypes when `CONFIG_DRM_XE_DISPLAY` is enabled and stub inline no-ops otherwise. Its role is configuration-dependent linkage control for xe core callers. Risk is low; the main study point is that callers can invoke display hooks unconditionally.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_bo.c`
Implements the display BO parent interface used by shared display code. Important symbols are protected-object detection, page reads, framebuffer init/fini/lookup, and the `xe_display_bo_interface` vtable; notable logic checks 64K physical-alignment requirements for some modifiers, enforces `XE_BO_FLAG_FORCE_WC`, and restricts dGFX framebuffers to VRAM or dma-buf import. Integration role is adapting xe BO semantics to display expectations; risks are the “cannot change caching mode when VM_BINDed” constraint and the dGFX placement rejection path returning `-EREMOTE`.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_bo.h`
Declares the exported `xe_display_bo_interface`. It is a thin linkage header with no local logic. No notable risks beyond interface drift.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_pcode.c`
Adapts xe root-tile PCODE helpers to the shared display pcode interface. Key functions are thin wrappers around `xe_pcode_read`, `xe_pcode_write_timeout`, and `xe_pcode_request`, exported via `xe_display_pcode_interface`. Integration role is simple delegation; study note is that all display PCODE traffic is routed to the root tile.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_pcode.h`
Declares the `xe_display_pcode_interface` export. It is a pure interface header. No local behavior.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_rpm.c`
Implements the display runtime-PM interface on top of xe PM helpers. Important behavior is returning the sentinel `INTEL_WAKEREF_DEF` (`ERR_PTR(-ENOENT)`) whenever a wakeref is conceptually held, mapping get/put calls to xe PM runtime APIs, and exposing `suspended()` via `pm_runtime_suspended`; it depends on intel display RPM types and xe PM/device headers. Integration role is compatibility glue for shared display power sequencing; risks are the three `assert_*` hooks being FIXME no-ops and the unusual sentinel convention that callers must tolerate.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_rpm.h`
Declares the exported `xe_display_rpm_interface`. It is linkage-only. No extra behavior.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_vma.h`
Defines xe’s minimal stand-in for `struct i915_vma`, containing a refcount, framebuffer BO pointer, optional DPT BO pointer, and GGTT node. This struct is central to framebuffer pinning paths in `xe_fb_pin.c` and initial-plane setup. Risk/study note: it is intentionally much smaller than real i915 VMA semantics, so shared code must only rely on this subset.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_display_wa.c`
Single helper exposing whether display WA `16023588340` applies, by querying the root MMIO GT WA table. It depends on shared display WA APIs plus xe device/WA headers and generated out-of-band WA metadata. Integration role is a narrow bridge from display code to xe WA database; risk is root-GT selection if future platforms need a different GT source.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_dsb_buffer.c`
Implements display state buffer allocation/access/flush for the shared DSB interface. Important behavior includes BO-backed command-buffer allocation in GGTT with WC mapping, read/write/fill helpers via `iosys_map`, GGTT offset exposure, and `flush_map()` using `xe_device_wmb()` plus `xe_device_l2_flush()` for DSB/MMIO coherency; it depends on xe BO/device headers and the parent interface. Integration role is the display-side command buffer backend; study notes: bounds checking exists only in `fill()`, and flush semantics are critical on dGFX/weak-ordering systems.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_dsb_buffer.h`
Declares the exported `xe_display_dsb_interface`. It is a thin interface header. No local logic.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_fb_pin.c`
Implements framebuffer pinning and GGTT/DPT mapping for display scanout, including rotated and remapped views. Important pieces are DPT writers (`write_dpt_*`), GGTT transform writers, `__xe_pin_fb_vma_dpt()`, `__xe_pin_fb_vma_ggtt()`, VMA reuse across plane states/fbdev, BO migration/validation/pinning, and unpin logic; it depends on display framebuffer/view types, xe BO/GGTT/PM/validation APIs, and the minimal `i915_vma`. Integration role is core scanout mapping logic; risks are high here: many layout calculations are tile/page based, DPT flush is mandatory, reuse depends on bytewise `memcmp()` of view state, and some code paths still carry TODOs about sharing mappings and framebuffer-specific pin semantics.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_frontbuffer.c`
Implements a small frontbuffer object wrapper for shared display code. Key behavior is allocation, refcounting with `kref`, `intel_frontbuffer_init/fini`, and holding a GEM object reference; `flush_for_display()` is currently empty. Integration role is lifetime bookkeeping between display frontbuffer tracking and xe GEM objects; risk is that display flush hooks are unimplemented, so any needed explicit cache/display sync must happen elsewhere.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_frontbuffer.h`
Declares the `xe_display_frontbuffer_interface` export. It is linkage-only. No runtime logic.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_hdcp_gsc.c`
Implements the display HDCP-over-GSC transport on xe. Important logic includes GSC readiness checks against media GT firmware/proxy state, two-page shared BO allocation for in/out messages, GSC packet submission via `xe_gsc_pkt_submit_kernel()`, header emission/parsing, retry-on-pending with up to 20 sleeps, and interface export through `xe_display_hdcp_interface`; dependencies include GSC proxy/submit helpers, BO mapping, PM/forcewake, and HDCP/GSC ABI headers. Integration role is the xe backend for shared display HDCP2.x code; risks are media-GT availability assumptions, the fixed two-page buffer model, and the retry loop’s latency/error behavior.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_hdcp_gsc.h`
Declares the `xe_display_hdcp_interface` export. It is a pure declaration header. No local logic.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_initial_plane.c`
Bridges firmware/boot-programmed initial scanout state into xe display. Important behavior includes early vblank wait by polling `PIPE_FRMTMSTMP`, reconstructing an initial BO from GGTT/stolen programming, validating dGFX initial-plane DM-bit and VRAM bounds, creating a framebuffer over that BO, pinning it to GGTT, and exporting through `xe_display_initial_plane_interface`; dependencies include display plane/fb helpers, GGTT/MMIO, and stolen/fbdev policy. Integration role is boot display takeover; risks are platform-specific assumptions about BAR/stolen layout and the possibility of discarding the initial plane if stolen-memory policy rejects large fbdev buffers.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_initial_plane.h`
Declares the `xe_display_initial_plane_interface` export. It is an interface-only header. No local behavior.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_panic.c`
Implements panic-path scanout buffer access for drm panic rendering. Important symbols are `struct intel_panic`, per-page mapping/unmapping helpers, `xe_panic_page_set_pixel()` with VRAM vs system-memory handling, and the exported `xe_display_panic_interface`; dependencies include DRM panic/cache APIs, intel framebuffer types, xe BOs, and resource cursors. Integration role is emergency rendering when normal mappings/locks are unavailable; risks are strict visibility limits for VRAM (`!xe_bo_is_visible_vram()` rejects setup) and the intentionally minimal, page-at-a-time mapping model.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_panic.h`
Declares the `xe_display_panic_interface` export. It is a thin declaration header. No local logic.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_stolen.c`
Implements display-side stolen-memory node allocation and query helpers on top of xe BO/stolen management. Important behavior includes constrained pinned stolen BO allocation within ranges, node removal, initialized/allocated checks, and translating a node to stolen offset/GPU address/size via resource cursors and `xe_ttm_stolen_gpu_offset()`; it depends on xe BO/stolen manager/validation helpers. Integration role is the parent-interface backend for shared display code that manages stolen allocations; risk is low, but callers must respect the 4K minimum start adjustment and pinned BO semantics.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_stolen.h`
Declares the `xe_display_stolen_interface` export. It is linkage-only. No runtime logic.

## `sources/bpf-next/drivers/gpu/drm/xe/display/xe_tdf.c`
Tiny bridge implementing `intel_td_flush()` by calling `xe_device_td_flush()`. It depends on intel display core/TDF APIs and the xe device definition. Integration role is exposing transient-data flush functionality to shared display code; no visible risks beyond relying on the xe device primitive.

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_alu_commands.h`
Defines command-streamer ALU instruction encodings and operand selectors. Important symbols are opcode constants, operand constants/macros, `CS_ALU_INSTR()` composition, and convenience builders like `CS_ALU_INSTR_LOAD()`/`STORE()`; it depends on `xe_instr_defs.h` for generic field helpers. Integration role is low-level batch-command construction; risk is entirely bitfield correctness, especially when mixing raw operand values with the convenience macros.

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_gfx_state_commands.h`
Defines the graphics-state command type/opcode layout and the `STATE_WRITE_INLINE` command constant. It depends on `xe_instr_defs.h` and mostly provides a typed wrapper around generic instruction headers. Integration role is shared encoding vocabulary for state packets; low direct risk.

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_gfxpipe_commands.h`
Large table of graphics pipeline command encodings, split across common, single-DW, compute, and 3D pipelines. Important symbols are `GFXPIPE_*` field masks, `*_CMD()` constructors, and the many named packet opcodes such as `PIPELINE_SELECT`, `STATE_BASE_ADDRESS`, and `CMD_3DSTATE_*`; it depends on `xe_instr_defs.h`. Integration role is batch-buffer assembly for render/compute/display-adjacent GPU programming; study notes: this is data-heavy and correctness depends on exact opcode/subopcode values, so cross-check packet length/field rules in users.

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_gpu_commands.h`
Defines assorted GPU command constants and bitfields outside the MI/GFXPIPE tables, including blit commands, `PIPE_CONTROL`, `MEM_COPY`, and platform-specific MOCS/CCS masks. It depends on `regs/xe_reg_defs.h`. Integration role is low-level packet assembly across blitter/render paths; risks are platform-conditioned masks like XE2 vs pre-XE2 variants and the dense `PIPE_CONTROL` flag set where invalid combinations are easy to form elsewhere.

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_gsc_commands.h`
Defines GSCCS-specific instruction headers for HECI packet submission and firmware load. Important symbols are `GSC_OPCODE`, `GSC_CMD_DATA_AND_LEN`, `GSC_HECI_CMD_PKT`, and `GSC_FW_LOAD`; it depends on `xe_instr_defs.h`. Integration role is very focused: batch submission to GSC engines. Study note: comments explain that the command header conflates “data” and “length” fields because current commands do not use both separately.

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_instr_defs.h`
Provides the generic instruction-header field definitions shared by all xe command-encoding headers. Important symbols are `XE_INSTR_CMD_TYPE`, command-type presets (`XE_INSTR_MI`, `XE_INSTR_GSC`, etc.), `XE_INSTR_LEN_MASK`, and `XE_INSTR_NUM_DW(x)`. This is the base bitfield vocabulary for all later instruction headers; risk is low but any mistake here corrupts every derived packet macro.

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_mfx_commands.h`
Defines video-pipe/MFX command encoding helpers and a small set of concrete commands (`MFX_WAIT`, `CRYPTO_KEY_EXCHANGE`). It depends on `xe_instr_defs.h` and adds subtype/opcode/subopcode field layout for video packets. Integration role is specialized media command construction; visible risk is limited by the small surface area here.

## `sources/bpf-next/drivers/gpu/drm/xe/instructions/xe_mi_commands.h`
Defines the MI command encoding set used across GT engines. Important symbols include core packets like `MI_NOOP`, `MI_BATCH_BUFFER_START/END`, `MI_LOAD_REGISTER_IMM`, `MI_STORE_DATA_IMM`, `MI_FLUSH_DW`, semaphore wait forms, and their field helpers; it depends on `xe_instr_defs.h`. Integration role is foundational batch programming for synchronization, register access, and control flow; study notes: several helpers encode instruction length indirectly, and there are both older/newer semaphore variants that callers must select appropriately.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_bars.h`
Defines PCI BAR indices used by xe: `GTTMMADR_BAR`, `LMEM_BAR`, and `VF_LMEM_BAR`. It is simple but ABI-relevant because other code derives MMIO/VRAM addresses from these constants. Risk is low unless platform BAR layouts diverge.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_engine_regs.h`
Large register-definition header for per-engine MMIO blocks. Important symbols include engine base offsets for render/media/compute/blit/GSC engines and many parameterized register macros such as `RING_TAIL`, `RING_HEAD`, `RING_CTL`, `RING_FORCE_TO_NONPRIV()`, context-control bits, mode bits, and engine-specific chicken/control registers; it depends on `asm/page.h` and `xe_reg_defs.h`. Integration role is core hardware programming and debug for engine command streamers; study notes: many registers use masked-write semantics, some fields encode sizes in pages not bytes, and a lot of macros are platform-family specific.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_eu_stall_regs.h`
Defines MMIO registers for XeHPC EU-stall sampling/reporting. Key symbols are `XEHPC_EUSTALL_BASE*`, report read/write pointers, overflow bit, and control fields for MOCS/sample rate; it depends on `xe_reg_defs.h`. Integration role is performance/debug instrumentation; risk is limited but clearly architecture-specific to XeHPC.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_gsc_regs.h`
Defines GSC/HECI MMIO base addresses and status/control registers. Important symbols are the per-platform HECI base constants, `HECI_H_CSR`, `HECI_FWSTS*`, `HECI_H_GS1`, and `GSCI_TIMER_STATUS`; it depends on `<linux/compiler.h>`, `<linux/types.h>`, and `xe_reg_defs.h`. Integration role is GSC firmware bring-up, proxy status, and reset tracking; study notes: comments explicitly warn that FWSTS meanings differ between HECI1 and HECI2.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_gt_regs.h`
Massive GT-wide register-definition header covering forcewake, GT/media offsets, MCR selectors, MOCS/L3 controls, power/RC states, fuse readout, performance-limit reasons, clock-gating/chicken bits, and many architecture-specific tuning registers. It depends on `xe_reg_defs.h` and serves as foundational hardware vocabulary for GT bring-up, power management, memory/cache setup, fuse discovery, and workarounds. Risks/study notes: many definitions are highly platform-specific or MCR/multicast-sensitive, several fields reuse “reserved” bits with architecture-dependent meaning, and callers must know whether a given macro is plain `XE_REG` or `XE_REG_MCR`.

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_gtt_defs.h`
Defines GGTT/PPGTT PTE/PDE bit meanings and masks, including PAT bits, address masks, VFID bits, GuC GGTT top, page-size bits, display-mapped bits, and presence/RW flags. This file is the low-level page-table vocabulary used by framebuffer/DPT/GGTT code. Integration role is memory-mapping correctness; risk is that many bits are generation-specific (`XELPG`, `XE2`) and easy to misuse if mixed across address-translation modes.
