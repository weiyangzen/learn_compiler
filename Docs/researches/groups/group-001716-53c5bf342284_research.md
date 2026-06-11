## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_rm.c`
- Purpose: DPU1 resource manager implementation. It instantiates HW block wrappers from the catalog, reserves/release shared display resources per CRTC, reserves SSPPs on demand, and exposes assigned resources/state dumps.
- Important symbols: `dpu_rm_init()` builds `rm->{mixer,merge_3d,pingpong,intf,wb,cwb,ctl,dspp,dsc,sspp,cdm}` arrays from catalog IDs; `reserved_by_other()` is the central ownership test; `_dpu_rm_reserve_lms/ctls/dsc/cdm/cwb_*()` implement topology-driven allocation; `dpu_rm_get_assigned_resources()` filters reserved blocks by type and CRTC.
- Dependencies/integration: Heavily coupled to catalog types (`dpu_mdss_cfg`, per-block cfg structs), HW init helpers (`dpu_hw_*_init`), `dpu_global_state` ownership arrays, DRM CRTC IDs, and tracepoints in `dpu_trace.h`. The pingpong/mixer/DSC pairing rules encode HW topology assumptions.
- Risks: allocation logic is greedy and order-sensitive, so valid alternative packings may be missed; `_dpu_rm_dsc_alloc()` fails immediately on parity mismatch instead of skipping to another DSC; CTL tracepoint uses loop index `i + CTL_0` rather than actual `ctl_idx[i]`, so tracing can misreport which CTL was reserved.
- Study notes: CWB support is parity-based (`odd LM -> odd CWB mux`, `even -> even`) and assumes dedicated `PINGPONG_CWB_*`; `has_legacy_ctls` changes CTL count semantics before/after core major 5; `dpu_rm_print_state()` is the quickest map of live resource ownership.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_rm.h`
- Purpose: Public interface and core data structures for DPU1 resource management.
- Important symbols: `struct dpu_rm` stores arrays of discovered HW blocks and `has_legacy_ctls`; `struct dpu_rm_sspp_requirements` drives SSPP feature matching; `struct msm_display_topology` is the reservation contract (`num_lm`, `num_intf`, `num_dspp`, `num_dsc`, `num_cdm`, `cwb_enabled`).
- Dependencies/integration: Pulls in `msm_kms.h` and `dpu_hw_top.h`; relies on `dpu_global_state` from elsewhere for ownership bookkeeping; inline accessors map enum IDs to `rm` arrays by subtracting enum base values.
- Risks: array indexing assumes enum ranges and catalog IDs stay aligned with `*_0` bases; `hw_sspp[SSPP_MAX - SSPP_NONE]` intentionally includes the `SSPP_NONE` offset convention, so callers must use the helper accessors.
- Study notes: This header shows the exact visible RM API surface: init, reserve/release, SSPP reserve/release, assigned-resource lookup, state printing, and direct accessors for INTF/WB/SSPP.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_trace.h`
- Purpose: Tracepoint definitions for DPU display, encoder, plane, IRQ, CTL, RM, VBIF, and debug counter activity.
- Important symbols: many `TRACE_EVENT`/`DEFINE_EVENT` blocks; helper macros `DPU_ATRACE_BEGIN/END/FUNC` and `DPU_ATRACE_INT`; RM-specific events include `trace_dpu_rm_reserve_ctls()` and `trace_dpu_rm_reserve_lms()`.
- Dependencies/integration: Includes DRM rectangle helpers plus DPU CRTC/encoder/plane/HW headers so tracepoint payloads can reference driver structs and enums; included by implementation files to emit `trace_*` calls.
- Risks: `dpu_enc_phys_vid_irq_enable` and `dpu_enc_phys_vid_irq_disable` print `__entry->drm_id` where `refcnt` is expected, so trace output is wrong for that field; `dpu_trace_counter` ignores the `pid` argument and records `current->tgid`.
- Study notes: Good source for understanding what the driver considers key lifecycle events. RM, CTL pending flush, PP/INTF TE, and command-mode completion traces are especially useful for correlating atomic commits with hardware behavior.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_vbif.c`
- Purpose: VBIF programming helpers for OT limit, QoS remap, error clearing, memory type initialization, and debugfs exposure.
- Important symbols: `_dpu_vbif_wait_for_xin_halt()` polls halt status with timeout; `_dpu_vbif_get_ot_limit()` chooses default/dynamic OT limit; `dpu_vbif_set_ot_limit()` applies OT, halts client, waits, then resumes; `dpu_vbif_set_qos_remap()` writes per-priority remap; debugfs exposes catalog-configured OT tables.
- Dependencies/integration: Operates through `dpu_kms->hw_vbif` and the `dpu_hw_vbif` ops table; uses tracepoints `trace_dpu_perf_set_ot` and `trace_dpu_vbif_wait_xin_halt_fail`.
- Risks: `dpu_vbif_set_ot_limit()` writes the limit before halting the client, so correctness depends on HW tolerating that ordering; `_dpu_vbif_get_ot_limit()` returns `-EINVAL` through a `u32` path on invalid args, which becomes a large unsigned value if misused.
- Study notes: Dynamic OT is only applied for WFD (`is_wfd`) and only if the VBIF advertises `DPU_VBIF_QOS_OTLIM`; the OT value is masked to 8 bits before programming.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_vbif.h`
- Purpose: Public parameter structs and function prototypes for VBIF configuration.
- Important symbols: `dpu_vbif_set_ot_params`, `dpu_vbif_set_qos_params`, and the exported helpers `dpu_vbif_set_ot_limit()`, `dpu_vbif_set_qos_remap()`, `dpu_vbif_clear_errors()`, `dpu_vbif_init_memtypes()`, `dpu_debugfs_vbif_init()`.
- Dependencies/integration: Includes `dpu_kms.h`; callers supply `dpu_kms` and small value objects rather than touching `dpu_hw_vbif` directly.
- Risks: `dpu_vbif_set_memtype_params` is declared here but unused in the visible implementation, suggesting either dead API surface or implementation elsewhere.
- Study notes: The exported interface is deliberately narrow: OT, QoS, error clear, memory types, and optional debugfs only.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_writeback.c`
- Purpose: DRM writeback connector implementation for DPU.
- Important symbols: `dpu_wb_conn_get_modes()` synthesizes no-EDID modes capped by `catalog->caps->max_mixer_width`; `dpu_wb_conn_atomic_check()` validates writeback FB size, `maxlinewidth`, and `DRM_FORMAT_MOD_LINEAR`; job hooks call `dpu_encoder_prepare_wb_job()` / `dpu_encoder_cleanup_wb_job()`.
- Dependencies/integration: Uses DRM writeback connector helpers, `dpu_kms` catalog limits, and encoder-side writeback job helpers.
- Risks: mode enumeration is intentionally conservative because bandwidth/source-split support is incomplete; only linear modifiers are accepted, so compressed/tiled WB paths are unsupported here.
- Study notes: The connector is lightweight: the encoder owns most real writeback work, while this file enforces mode/job constraints and connector registration.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_writeback.h`
- Purpose: Writeback connector wrapper type and init prototype.
- Important symbols: `struct dpu_wb_connector` extends `drm_writeback_connector` with `wb_enc` and `maxlinewidth`; `to_dpu_wb_conn()` container helper; `dpu_writeback_init()`.
- Dependencies/integration: Couples DRM writeback objects to DPU encoder code via `dpu_encoder_phys.h`.
- Risks: State is intentionally minimal; width limits are cached here, so any runtime catalog change would not propagate.
- Study notes: Useful mostly as the ownership bridge between DRM WB core and DPU encoder helpers.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_crtc.c`
- Purpose: MDP4 CRTC implementation, including mode programming, plane-to-mixer routing, vblank/error IRQ handling, page-flip completion, and legacy hardware cursor support.
- Important symbols: `struct mdp4_crtc` tracks overlay/DMA routing, pending flip/cursor work, and IRQ hooks; `crtc_flush()` builds overlay flush masks from attached planes; `blend_setup()` programs stage alpha ops; `update_cursor()` swaps cursor BOs from vblank IRQ context; `mdp4_crtc_wait_for_flush_done()` waits on overlay flush register clear.
- Dependencies/integration: Uses MDP4 register helpers from `mdp4_kms.h`, DRM atomic helpers, `msm_gem` pinning, and `mdp_irq_*` registration. Plane routing depends on `mdp4_plane_pipe()`.
- Risks: several TODO/XXX markers (`atomic_check`, property handling elsewhere, fixed plane-stage mapping); cursor updates depend on IRQ timing because most cursor registers are not double-buffered; `complete_flip()` ignores its `file` argument.
- Study notes: Two independent pending paths exist: page flips and cursor updates. Vblank IRQ drains both, while error IRQ simply re-flushes. Fixed overlay-stage mapping (`idxs[]`) is central to how MDP4 mixes planes.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_dsi_encoder.c`
- Purpose: MDP4 DSI video-mode encoder programming and enable/disable sequencing.
- Important symbols: `mdp4_dsi_encoder_mode_set()` converts DRM timings into DSI register values; `mdp4_dsi_encoder_enable()` configures DMA packing and routes the CRTC to `INTF_DSI_VIDEO`; `disable()` clears enable and waits for primary vsync so disable latches.
- Dependencies/integration: Uses `mdp4_crtc_set_config()` and `mdp4_crtc_set_intf()` plus direct register writes; compiled only under `CONFIG_DRM_MSM_DSI`.
- Risks: only video-mode DSI is implemented here; `dsi_hsync_skew` and panel-dependent polarity details are hard-coded placeholders.
- Study notes: This is a minimal encoder wrapper: it mostly translates mode timings and toggles `REG_MDP4_DSI_ENABLE`.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_dtv_encoder.c`
- Purpose: MDP4 DTV/HDMI-style encoder handling for external timing generation and clock control.
- Important symbols: `struct mdp4_dtv_encoder` stores `hdmi_clk`, `mdp_clk`, and pixel clock; `mode_set()` computes DTV timing registers; `enable()` sets DMA config, routes to `INTF_LCDC_DTV`, programs/starts clocks, then enables timing engine; `mdp4_dtv_round_pixclk()` exposes clock rounding.
- Dependencies/integration: Depends on two clocks from DT/device, CRTC helpers for routing/config, and external HDMI modeset init in `mdp4_kms.c`.
- Risks: enable path logs clock failures but still proceeds, which can leave partially enabled state; `bsc` exists in the struct but is unused in visible code.
- Study notes: Unlike the DSI encoder, this block actively owns clock rate selection and gate control.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_irq.c`
- Purpose: MDP4 IRQ mask programming, shared error handling, IRQ install/uninstall, top-level IRQ dispatch, and vblank enable/disable hooks.
- Important symbols: `mdp4_set_irqmask()` programs clear/enable registers; `mdp4_irq()` reads enabled status, clears it, dispatches registered `mdp_irq` handlers, and notifies DRM vblank per CRTC; `mdp4_irq_error_handler()` optionally dumps DRM state under rate limit.
- Dependencies/integration: Bridges MDP4 register space to generic `mdp_irq_*` / `mdp_dispatch_irqs()` infrastructure and DRM vblank core.
- Risks: assumes status clear-on-write semantics are correct for `REG_MDP4_INTR_CLEAR`; vblank delivery depends on each CRTC exposing the right mask via `mdp4_crtc_vblank()`.
- Study notes: This file is the common IRQ plumbing for all MDP4 display blocks; per-CRTC and per-encoder handlers are registered elsewhere.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_kms.c`
- Purpose: Core MDP4 KMS bring-up, modeset topology construction, power/clock gating, MMU setup, platform probe, and KMS function table wiring.
- Important symbols: `mdp4_hw_init()` applies baseline register programming based on revision/clock; `modeset_init()` constructs fixed plane/CRTC/interface topology; `mdp4_kms_init()` validates HW revision, enables runtime PM, shuts down bootloader display paths, initializes VM, modeset objects, blank cursor BO, and mode limits; `kms_funcs` advertises IRQ/commit/wait/destroy hooks.
- Dependencies/integration: Central integration point for DRM device, `msm_kms`, MMU/VM, HDMI/DSI/LVDS modeset helpers, clocks/regulator, and platform driver registration.
- Risks: many paths are fixed-function and conservative (`DMA_P`/`DMA_E` only, max mode 2048x2048, TODO flush path); `mdp4_enable()`/`mdp4_disable()` ignore clock API return values; global topology comments show the design is intentionally inflexible.
- Study notes: Good file for understanding the MDP4 display architecture exposed upstream: two CRTCs, fixed RGB/VG plane usage, and mutually exclusive LVDS/DSI on the primary path.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_kms.h`
- Purpose: Shared MDP4 KMS definitions, register read/write helpers, pipe/flush/IRQ mapping helpers, and public init prototypes.
- Important symbols: `struct mdp4_kms`; inline helpers `mdp4_write/read`, `pipe2flush()`, `ovlp2flush()`, `dma2irq()`, `dma2err()`, `mixercfg()`, `mdp4_pipe_caps()`.
- Dependencies/integration: Includes `mdp4.xml.h` register definitions and generic MSM/MDP KMS headers; helper mappings are consumed across CRTC, plane, encoder, and IRQ code.
- Risks: several mappings are hard-coded and partial, notably `dma2err(DMA_S) -> 0 /* ??? */`; `mixercfg()` warns on invalid pipe but otherwise returns partially modified config.
- Study notes: This header captures most MDP4 hardware encoding conventions used by the rest of the driver.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_lcdc_encoder.c`
- Purpose: MDP4 LCDC/LVDS encoder, including timing programming, LVDS PHY lane mux setup, regulator/clock management, and mode validation.
- Important symbols: `setup_phy()` programs large per-bpp LVDS mux tables and lane enables; `mode_set()` computes LCDC timing registers; `enable()` chooses 18bpp DMA packing/dither defaults, routes to `INTF_LCDC_DTV`, enables regulators/clock, calls `setup_phy()`, then enables LCDC; `mode_valid()` requires exact clock rounding.
- Dependencies/integration: Uses connector display info to infer BPC, `mdp4_get_lcdc_clock()` for PLL-backed clock, bulk regulators, and CRTC routing helpers.
- Risks: PHY setup is heavily hard-coded (`nchan = 1`, `swap = 0`, default 18bpp fallback); enable path logs regulator/clock failures but continues; exact clock matching in `mode_valid()` can reject modes that might otherwise be tolerable.
- Study notes: This is the most board/panel-assumptive MDP4 encoder path in the prompt, and the large LVDS bit-mux tables are the key hardware-specific content.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_lvds_pll.c`
- Purpose: Simple LVDS PLL clock provider for MDP4 LCDC/LVDS.
- Important symbols: `struct mdp4_lvds_pll`; `freqtbl[]` holds per-rate register programming; `find_rate()` selects the nearest supported table entry; `mdp4_lvds_pll_enable()` resets/programs PLL and busy-waits for lock; `mdp4_get_lcdc_clock()` registers the PLL HW and falls back to using it directly if `"lcdc_clk"` is absent.
- Dependencies/integration: Hooks into common clock framework, DT clock provider APIs, and MDP4 MMIO access.
- Risks: visible frequency table has only one entry, so rate support is extremely narrow; PLL lock wait has no timeout and can spin forever on broken hardware.
- Study notes: This file matters mostly for legacy LVDS bring-up; it is isolated from the rest of the modeset path except through the clock handle returned to the LCDC encoder.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp4/mdp4_plane.c`
- Purpose: MDP4 plane implementation: framebuffer prep/cleanup, format handling, scaling/CSc programming, and scanout register updates.
- Important symbols: `mdp4_get_frame_format()` only special-cases tiled `NV12`; `mdp4_plane_mode_set()` programs source/destination geometry, scaling mode/phase steps, format unpacking, optional YUV->RGB CSC, and tile frame size; `mdp4_plane_init()` selects format lists based on `mdp4_pipe_caps()` and registers universal planes.
- Dependencies/integration: Uses MSM framebuffer helpers for IOVA and format metadata, MDP CSC defaults, DRM atomic helpers, and MDP4 register helpers.
- Risks: `mdp4_plane_prepare_fb()` ignores the return value from `drm_gem_plane_helper_prepare_fb()`; atomic check is a stub, so scaling/range failures happen late in `atomic_update`; properties are declared but unimplemented (`install_properties`, `set_property` are XXX stubs).
- Study notes: Scaling unit selection for YUV is heuristic (`FIR`, `PIXEL_RPT`, `MN_PHASE`) and phase step defaults to `0x20000000`; only Samsung 64x32 tile modifier is recognized.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_cfg.c`
- Purpose: Static hardware-configuration database and runtime selector for MDP5 revisions.
- Important symbols: multiple `static const struct mdp5_cfg_hw ..._config` tables describe block counts, base offsets, caps, LM instances, interface maps, performance inefficiency factors, and max clocks; global `const struct mdp5_cfg_hw *mdp5_cfg`; `mdp5_cfg_init()` picks a table by major/minor revision and publishes it.
- Dependencies/integration: Consumed by MDP5 KMS/CTL/plane/mixer code and by generated register headers via the exported global `mdp5_cfg`.
- Risks: `mdp5_cfg` is a single global pointer, so heterogeneous simultaneous MDP5 instances would conflict; correctness is table-driven, so a wrong revision mapping silently poisons all later register/block assumptions.
- Study notes: The config tables encode major architectural differences: SMP presence, source-split capability, DSC/CDM presence, cursor pipe counts, LM pairings, and virtual/writeback-capable mixers.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_cfg.h`
- Purpose: Data model for MDP5 hardware configuration tables and config-handler API.
- Important symbols: block structs (`mdp5_sub_block`, `mdp5_lm_block`, `mdp5_pipe_block`, `mdp5_ctl_block`, `mdp5_smp_block`, `mdp5_intf_block`, `mdp5_perf_block`, `mdp5_cfg_hw`), limits (`MAX_CTL`, `MAX_BASES`, `MAX_SMP_BLOCKS`, `MAX_CLIENTS`), and `mdp5_cfg_intf_is_virtual()`.
- Dependencies/integration: Shared across the whole MDP5 stack; `extern const struct mdp5_cfg_hw *mdp5_cfg` is the global selected config consumed by other code.
- Risks: static array sizes cap supported hardware description width; many subsystems assume these limits match every shipped config table.
- Study notes: `mdp5_cfg_hw` is the canonical shape of an MDP5 target: block inventory plus performance factors and interface connectivity.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_cmd_encoder.c`
- Purpose: Command-mode MDP5 encoder support, centered on pingpong tearcheck setup and START/enable sequencing.
- Important symbols: `pingpong_tearcheck_setup()` programs PP sync/threshold/autorefresh registers from mode timing and `vsync_clk`; `pingpong_tearcheck_enable()/disable()` manage the clock and `REG_MDP5_PP_TEAR_CHECK_EN`; `mdp5_cmd_encoder_enable()/disable()` coordinate CTL encoder state and encoder flush/commit.
- Dependencies/integration: Requires a DSI command-mode interface, the CRTC pipeline/mixer, CTL helpers, and `mdp5_kms->vsync_clk`.
- Risks: comment states tearcheck currently emits at roughly half the desired panel refresh rate as a stability fallback because panel interrupts are not wired up yet; any `vsync_clk` bring-up issue disables command-mode enable entirely.
- Study notes: This file explains why command mode needs PP_DONE completion and explicit START semantics while video mode does not.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_crtc.c`
- Purpose: Main MDP5 CRTC implementation with atomic plane staging, mixer/CTL pipeline setup, source-split handling, cursor support, commit/vblank/PP_DONE synchronization, and scanout timing queries.
- Important symbols: `struct mdp5_crtc` carries IRQs, completion, cursor state, and mixer lock; `mdp5_crtc_atomic_check()` sorts visible planes by `normalized_zpos`, assigns stages, requests right mixer if needed, and marks command-mode planes dirtyfb-sensitive; `blend_setup()` converts plane alpha/blend modes into LM registers and CTL blend tables; `crtc_flush_all()` gathers flush bits from all visible planes and mixers; `mdp5_crtc_wait_for_commit_done()` switches between PP_DONE and vblank-based waits.
- Dependencies/integration: Deeply integrated with CTL manager, mixer assignment/release helpers, encoder-provided interface mode, plane flush helpers, runtime PM, MSM GEM for legacy LM cursors, and DRM vblank/atomic core.
- Risks: old LM cursor API is kept alongside cursor planes and is explicitly deprecated; pipeline assignment is stateful and order-dependent; command-mode completion depends on PP_DONE IRQ registration and completion reinit timing.
- Study notes: Source split is decided both by plane topology (`r_hwpipe`) and by mode width exceeding `hw_cfg->lm.max_width`. Cursor ROI logic supports negative coordinates by cropping inside the cursor image.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_ctl.c`
- Purpose: CTL pool manager and per-CTL programming layer for MDP5 pipelines, blending, cursor routing, flush/START sequencing, and resource allocation.
- Important symbols: `struct mdp5_ctl` tracks status, encoder-enabled state, pending flush bits, CTL-trigger requirements, and cursor routing; `mdp5_ctl_set_pipeline()` programs interface selection and CTL op mode; `mdp5_ctl_blend()` writes per-mixer layer register composition; `mdp5_ctl_commit()` handles SW fixups, deferred flush accumulation, CTL-trigger flushing, and optional START signaling; `mdp5_ctlm_request()` allocates CTLs with a booking policy.
- Dependencies/integration: Uses `mdp5_cfg` flush masks and LM counts, shared `resource_lock` in `mdp5_kms`, pipeline structs from CRTC/encoder code, and `mdp_irq`-driven commit completion polling elsewhere.
- Risks: `ctl_write/read()` ignore `reg_offset` and rely on `REG_MDP5_CTL_*` macros encoding the CTL ID, as noted by TODO; `fix_sw_flush()` only covers one shared-bit case (cursor/LM), so other shared flush encodings would need explicit additions; CTL booking policy is hard-coded around interface numbers 1/2.
- Study notes: This is the file that explains why some atomic updates defer `start=false` until encoder enable. `pending_ctl_trigger` is the key mechanism that forces CTL register flushes when blend/cursor state changed.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_ctl.h`
- Purpose: Public CTL manager and CTL operation API.
- Important symbols: `mdp5_ctlm_init()`, `mdp5_ctlm_request()`, `mdp5_ctl_set_pipeline()`, `mdp5_ctl_set_encoder_state()`, `mdp5_ctl_set_cursor()`, `mdp5_ctl_blend()`, and flush mask helpers for LM/pipe/cursor/encoder; `MAX_PIPE_STAGE` defines left/right pipe slots per stage.
- Dependencies/integration: Shared by CRTC and encoder code; stage arrays passed into `mdp5_ctl_blend()` are produced by CRTC blend setup.
- Risks: no release API is visible here, so CTL lifetime management is handled elsewhere; callers must know to flush CTL registers after blend/cursor changes.
- Study notes: Minimal but important contract header for understanding MDP5 atomic programming flow.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_encoder.c`
- Purpose: Common MDP5 encoder implementation that dispatches between video-mode and command-mode behavior and binds a CTL plus interface to a DRM encoder.
- Important symbols: `mdp5_vid_encoder_mode_set()` programs generic INTF timing and panel format registers; `mdp5_vid_encoder_enable()/disable()` toggle timing engine and CTL encoder state; `mdp5_encoder_atomic_check()` injects `ctl` and `pipeline.intf` into CRTC state and sets `defer_start` on full modesets; `mdp5_encoder_set_intf_mode()` switches DSI between command/video mode.
- Dependencies/integration: Coupled to `mdp5_cmd_encoder.c`, CTL helpers, CRTC pipeline state, connector BPC info, and MDP5 INTF register model.
- Risks: DSI path refuses active-low sync polarity and silently leaves them unset; `enable()` re-runs mode set from current CRTC state, so mode programming is split across atomic check/enable paths; panel format uses a hard-coded base (`0x2100`) plus BPC-dependent low bits.
- Study notes: The encoder is the bridge where CRTC state learns which interface/CTL it is driving. `defer_start` is the visible mechanism that coordinates full modesets with later encoder enable.

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_irq.c`
- Purpose: MDP5 interrupt mask programming, global error IRQ handling, top-level IRQ dispatch, and vblank mask management with runtime PM protection.
- Important symbols: `mdp5_set_irqmask()`, `mdp5_irq_preinstall()/postinstall()/uninstall()`, `mdp5_irq()` top-half, and `mdp5_enable_vblank()/disable_vblank()`.
- Dependencies/integration: Uses runtime PM around register access, generic `mdp_irq` dispatch, and `mdp5_crtc_vblank()` masks for DRM vblank accounting.
- Risks: as with MDP4, correctness depends on per-CRTC vblank mask programming staying aligned with active interfaces/mixers; install/uninstall assume PM resume succeeds.
- Study notes: Compared with MDP4, the same overall IRQ pattern is retained but wrapped in PM runtime guards because MDP5 blocks may be powered off between operations.
