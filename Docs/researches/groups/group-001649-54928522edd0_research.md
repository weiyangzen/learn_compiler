## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_color.c`
- Purpose: central i915 display color-management implementation across generations, covering atomic validation, LUT/CSC assignment, MMIO/DSB programming, readback, equality checks, and plane-level HDR/3D LUT programming.
- Important symbols/configuration: `struct intel_color_funcs` is the per-platform vtable; `*_color_check()`, `*_assign_luts()`, `*_assign_csc()`, `*_load_luts()`, `*_read_luts()`, and `*_lut_equal()` encode the generation split. Fixed-point conversion helpers like `ctm_to_twos_complement()`, `ILK_CSC_COEFF_FP`, and `create_resized_lut()` are the core data-shaping utilities.
- Dependencies/integration: tightly coupled to `intel_crtc_state`, `intel_plane_state`, DRM color blobs/CTM/LUT helpers, `intel_de_*` MMIO accessors, DSB submission (`intel_dsb_*`), VRR/PSR workarounds, and display-version/platform feature gates such as `DISPLAY_VER()`, `HAS_GMCH()`, `HAS_DOUBLE_BUFFERED_LUT()`.
- Risks/study notes: this file carries many hardware workarounds and generation-specific invariants, so behavior is easy to regress when moving logic between hooks. Readback is intentionally incomplete for some modes (`ICL` multi-segment gamma only checks the superfine segment). The Xe_LPD HDR plane LUT code is visibly unfinished (`TODO` comments), and `xelpd_program_plane_pre_csc_lut()` has a suspicious `while (i++ > 130)` clamp loop that deserves scrutiny.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_color.h`
- Purpose: public interface for the display color subsystem used by CRTC and plane commit paths.
- Important symbols/configuration: exposes lifecycle (`intel_color_init()`, `intel_color_init_hooks()`, `intel_color_crtc_init()`), atomic/commit helpers (`intel_color_check()`, `intel_color_prepare_commit()`, `intel_color_commit_*()`), state readback/comparison (`intel_color_get_config()`, `intel_color_lut_equal()`), and plane pipeline entry points.
- Dependencies/integration: depends on forward declarations for display, CRTC, plane, DSB, and DRM blob types; included by CRTC/plane/display code rather than owning any policy itself.
- Risks/study notes: the header shows the color subsystem spans both pipe-level and plane-level programming, so callers need to understand whether they are interacting with CRTC color state, plane HDR state, or DSB staging.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_color_pipeline.c`
- Purpose: builds DRM color-pipeline UAPI objects for planes by instantiating `drm_colorop` chains that reflect exposed hardware blocks.
- Important symbols/configuration: `MAX_COLOR_PIPELINES=1`, `MAX_COLOROP=4`, `PLANE_DEGAMMA_SIZE=128`, `PLANE_GAMMA_SIZE=32`; pipeline layouts are encoded in `xe3plpd_primary_plane_pipeline[]` and `hdr_plane_pipeline[]`. `intel_color_pipeline_plane_add_colorop()` maps Intel block IDs to DRM colorop initializers.
- Dependencies/integration: depends on `intel_colorop` allocation/destruction, DRM plane colorop helpers, `icl_is_hdr_plane()`, and `intel_color_crtc_has_3dlut()` to decide what userspace sees.
- Risks/study notes: only HDR planes get a pipeline, and 3D LUT is intentionally exposed only on the primary plane to avoid shared-resource commit failures. The implementation currently exports exactly one pipeline, so future multi-pipeline hardware would require broader plumbing.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_color_pipeline.h`
- Purpose: declaration boundary for plane color-pipeline initialization.
- Important symbols/configuration: single entry point `intel_color_pipeline_plane_init()`.
- Dependencies/integration: used by plane setup code to attach the DRM color-pipeline property.
- Risks/study notes: the minimal API indicates almost all policy lives in the `.c` file; callers only control target plane and pipe.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_color_regs.h`
- Purpose: register map and bitfield definitions for display color hardware across legacy palette, pipe CSC, output CSC, CGM/WGC, degamma/gamma LUTs, and 3D LUT blocks.
- Important symbols/configuration: key groups are `GAMMA_MODE`, `PIPE_CSC_*`, `PIPE_CSC_OUTPUT_*`, `PREC_PAL_*`, `PRE_CSC_GAMC_*`, `CGM_PIPE_*`, and `LUT_3D_*`; shared encodings like `GAMMA_MODE_MODE_SPLIT` and `GAMMA_MODE_MODE_12BIT_MULTI_SEG` reuse the same bits on different generations.
- Dependencies/integration: consumed heavily by `intel_color.c`; relies on register-construction helpers from `intel_display_reg_defs.h`.
- Risks/study notes: several comments document hardware restrictions, especially IVB/HSW `PAL_PREC_INDEX` auto-increment behavior. The header is effectively part of the MMIO ABI for the driver, so any incorrect bitfield definition would corrupt programming across multiple generations.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_colorop.c`
- Purpose: tiny allocator/factory/destructor layer for Intel-specific wrappers around DRM color operations.
- Important symbols/configuration: `to_intel_colorop()`, `intel_colorop_alloc()`, `intel_colorop_create()`, and `intel_colorop_destroy()`.
- Dependencies/integration: used by `intel_color_pipeline.c` when building per-plane color pipelines; depends on `drm_colorop_cleanup()` and the `intel_colorop` type definition from elsewhere in the tree.
- Risks/study notes: very small, but it establishes ownership rules: create with Intel wrapper, destroy through DRM cleanup plus wrapper free.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_colorop.h`
- Purpose: declarations for Intel colorop helpers.
- Important symbols/configuration: exposes conversion, allocation, creation, and destruction helpers.
- Dependencies/integration: shared by color-pipeline code; assumes the concrete `struct intel_colorop` and `enum intel_color_block` exist in other headers.
- Risks/study notes: thin API surface; the main value is making ownership/typing explicit at call sites.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_combo_phy.c`
- Purpose: initialization, verification, teardown, and lane-power management for ICL-era combo PHYs.
- Important symbols/configuration: `icl_procmon_values[]` holds reference settings keyed by process/voltage straps; `icl_combo_phys_init()/uninit()` program and verify PHY state; `intel_combo_phy_power_up_lanes()` translates DSI/DP/eDP lane topology into `PWR_DOWN_LN_*` masks.
- Dependencies/integration: uses combo-PHY MMIO definitions, VBT/BIOS presence queries, platform feature flags, power-compensation master/slave topology, and DE register helpers.
- Risks/study notes: the code is full of platform-specific exceptions (`ADL-S`, `EHL`, `DG1`, `RKL`) and relies on firmware/VBT accuracy for mux decisions. Verification is intentionally tolerant in some cases due to known IFWI issues, which means unexpected hardware state may be logged but not treated as fatal.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_combo_phy.h`
- Purpose: exported combo-PHY control API.
- Important symbols/configuration: init/uninit plus `intel_combo_phy_power_up_lanes()`.
- Dependencies/integration: called from display bring-up and link-training paths that need PHY ownership and lane masking.
- Risks/study notes: the API surface shows this module owns only common PHY state, not per-protocol training details.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_combo_phy_regs.h`
- Purpose: MMIO base addresses and bitfield definitions for combo PHY CL/COMP/PCS/TX/DPHY blocks.
- Important symbols/configuration: `_ICL_COMBOPHY()` selects the base per PHY; notable fields include `COMP_INIT`, `IREFGEN`, `PWR_DOWN_LN_*`, `DCC_MODE_SELECT_MASK`, and `ICL_PORT_TX_DW8_ODCC_CLK_*`.
- Dependencies/integration: consumed by `intel_combo_phy.c` and likely by link-training code elsewhere; built on `intel_display_reg_defs.h`.
- Risks/study notes: many macros encode lane/group/aux address families; mistakes here can silently point programming at the wrong PHY region. The header also captures which fields are per-lane vs per-group, which is crucial when reading the init code.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_connector.c`
- Purpose: common Intel connector allocation, lifetime, mode-update, hotplug-retry work, and connector-property attachment code.
- Important symbols/configuration: `intel_connector_alloc()/free()/destroy()`, `intel_connector_queue_modeset_retry_work()`, EDID helpers, and property attachers for audio, broadcast RGB, aspect ratio, colorspace, and scaling mode.
- Dependencies/integration: sits between DRM connector core and Intel subsystems like panel, HDCP, debugfs, and encoder attachment; reused by concrete connector drivers such as CRT/HDMI/DP.
- Risks/study notes: initialization intentionally over-allocates connector state as `intel_digital_connector_state`, then relies on later replacement if a smaller state is sufficient. The retry work uses connector refcounting carefully; mismatched queue/cancel behavior would leak or underflow references.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_connector.h`
- Purpose: shared connector helper declarations.
- Important symbols/configuration: lifecycle helpers, mode/EDID helpers, common property attachers, and retry-work control.
- Dependencies/integration: included by concrete connector implementations and common display code.
- Risks/study notes: this is the stable interface for connector drivers; the breadth of helpers shows Intel keeps generic connector behavior centralized rather than duplicating it per output type.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crt.c`
- Purpose: full analog CRT connector/encoder implementation, including probing, EDID retrieval, hotplug/load-detect, mode validation, DPMS, and platform-specific enable/disable sequences.
- Important symbols/configuration: `struct intel_crt` adds `force_hotplug_required` and `adpa_reg`; detection flows through `intel_crt_detect_hotplug()`, `intel_crt_detect_ddc()`, and `intel_crt_load_detect()`. Config/enable paths split across legacy, PCH-split, and HSW/DDI variants.
- Dependencies/integration: uses generic connector helpers, GMBUS/DDC, hotplug IRQ helpers, load-detect pipe acquisition, PCH/DDI/FDI sequencing, and CRT register definitions.
- Risks/study notes: analog detection is fragile by design, so the code contains DMI blacklists, GPIO bit-bang EDID fallback, forced hotplug triggers, and explicit refusal to run load-detect on HPD-capable systems. `intel_crt_init()` also probes whether DAC enable “sticks” to infer fuse-off status, a notable hardware quirk.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crt.h`
- Purpose: exported CRT helper API, with no-op stubs when `I915` is not enabled.
- Important symbols/configuration: `intel_crt_port_enabled()`, `intel_crt_init()`, `intel_crt_reset()`.
- Dependencies/integration: used by display init and state-check paths; the conditional stub pattern avoids ifdefs at call sites.
- Risks/study notes: the `#ifdef I915` split makes the header dual-use in modular builds, so callers can compile cleanly without the CRT implementation.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crt_regs.h`
- Purpose: ADPA register and bit definitions for analog CRT output control and hotplug detection.
- Important symbols/configuration: `ADPA`, `PCH_ADPA`, `VLV_ADPA`, plus DAC enable, pipe select, hotplug timing/voltage fields, and sync polarity bits.
- Dependencies/integration: used directly by `intel_crt.c` for detection, mode flags, and DPMS programming.
- Risks/study notes: these fields are old but still central to analog support; the hotplug macros explain why the CRT driver assembles fairly dense bit patterns during reset and detect cycles.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crtc.c`
- Purpose: CRTC object creation/destruction plus vblank/event/update orchestration for atomic commits.
- Important symbols/configuration: `intel_pipe_update_start()/end()` implement the vblank-evasion critical section; `intel_crtc_vblank_on()/off()` manage DRM vblank state; `intel_crtc_init()` builds per-pipe CRTCs and planes; `intel_crtc_vblank_work()` runs deferred LUT loads when direct double-buffering/DSB is unavailable.
- Dependencies/integration: heavily connected to color, cursor, PSR, VRR, plane creation, debugfs, CRC, and DRM vblank work. `intel_color_crtc_init()` is called during CRTC creation, and color update decisions feed back into vblank work scheduling.
- Risks/study notes: commit timing is delicate because the code disables local IRQs inside the update window and manually arms events or deferred workers depending on commit type. Pipe reordering on discrete platforms (`A,C,B,D`) is a user-visible policy choice intended to preserve joiner flexibility.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crtc.h`
- Purpose: declarations for CRTC lifecycle, vblank management, update synchronization, and basic bandwidth helpers.
- Important symbols/configuration: `VBLANK_EVASION_TIME_US` is build-dependent (`CONFIG_PROVE_LOCKING` increases the margin); exposes `intel_pipe_update_start()/end()`, vblank helpers, CRTC lookup, and bandwidth summarizers.
- Dependencies/integration: consumed throughout the display atomic pipeline by encoders, planes, and commit code.
- Risks/study notes: the header makes the vblank-evasion contract explicit, which is important because callers must pair start/end correctly and understand that update timing is a first-class concern in this driver.
