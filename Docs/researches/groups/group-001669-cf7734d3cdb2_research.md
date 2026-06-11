## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vbt_defs.h`
- Purpose: private VBT/BDB schema header for `intel_bios.c`; it defines packed on-disk/firmware data layouts for Intel display BIOS parsing and explicitly rejects inclusion outside that parser via `_INTEL_BIOS_PRIVATE`.
- Important symbols/configuration: `vbt_header`, `bdb_header`, `enum bdb_block_id`, `child_device_config`, and many block-specific structs (`bdb_general_features`, `bdb_edp`, `bdb_lfp_*`, `bdb_compression_parameters`, etc.). Version comments on fields are critical because the same struct tail is reused across evolving BDB revisions.
- Dependencies: includes `intel_dsi_vbt_defs.h`; relies on kernel bit macros like `BIT_U32()`/`GENMASK()` and `__packed` layout guarantees. The header is ABI-like: offsets and bitfields must match firmware blobs exactly.
- Integration role: serves as the canonical parsing contract between raw VBT bytes and higher-level display setup for ports, panel timing, backlight, DSC/compression, MIPI, VRR-related power features, child device routing, and connector capabilities.
- Risks: heavy use of C bitfields in packed structs is layout-sensitive; parsing must gate on BDB version or fields will be misinterpreted. Several reused IDs or renamed blocks (`BDB_DOT_CLOCK_OVERRIDE_ALM`/`BDB_PSR`) and many “???“ version notes indicate documentation gaps.
- Study notes: start with `enum bdb_block_id`, then `child_device_config`, `bdb_edp`, `bdb_lfp_*`, and `bdb_compression_parameters`; those appear most relevant to modern DP/eDP/DSC bring-up.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vdsc.c`
- Purpose: implements Intel source-side DSC/VDSC policy, parameter computation, PPS programming, hardware enable/disable, state readout, and CDCLK impact estimation.
- Important symbols/configuration: `intel_dsc_source_support()`, `intel_dsc_get_slice_config()`, `intel_dsc_compute_params()`, `calculate_rc_params()`, `intel_dsc_pps_configure()`, `intel_dsc_enable()/disable()`, `intel_dsc_get_config()`, `intel_vdsc_min_cdclk()`. Slice topology is represented by `intel_dsc_slice_config`; PPS fields are stored in `drm_dsc_config`.
- Dependencies: uses DRM DSC helpers (`drm_dsc_*`, `drm_dsc_pps_payload_pack()`), fixed-point helpers, Intel display power/reference APIs, joiner helpers, register I/O via `intel_de_*`, QP lookup tables, and register definitions from `intel_vdsc_regs.h`.
- Integration role: sits between mode validation/CRTC state assembly and hardware programming. It also bridges transport-specific PPS delivery for DSI (`mipi_dsi_picture_parameter_set()`) and DP (`write_infoframe(... DP_SDP_PPS ...)`).
- Risks: many paths are platform-conditional (`DISPLAY_VER`, `HAS_DSC_*`, Rocket Lake, native 4:2:0 only on v14+). The DSI DSC 1.1 special case intentionally avoids interpolated RC params because panel VBT tables may be hardcoded; getting this wrong can create visible corruption.
- Study notes: follow the lifecycle: slice config selection -> `intel_dsc_compute_params()` -> register packing in `intel_dsc_pps_configure()` -> `intel_dsc_enable()` -> readback via `intel_dsc_get_config()`. The read/write symmetry is useful for debugging.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vdsc.h`
- Purpose: public interface for the VDSC/DSC implementation used elsewhere in the i915 display stack.
- Important symbols/configuration: declares compute/program/readback helpers, power-domain selection, PPS emission for DSI/DP, SU/ET programming, state dump, bubble-adjusted pixel-rate calculation, and CDCLK/prefill helpers.
- Dependencies: forward-declares core display types (`intel_crtc_state`, `intel_display`, `intel_encoder`, `intel_dsb`, `intel_dsc_slice_config`) to avoid pulling heavy headers.
- Integration role: this is the contract consumed by atomic check/commit, encoder code, and prefill/watermark logic.
- Risks: one declaration stands out: `intel_dsc_get_bigjoiner_secondary()` is declared here but not implemented in the visible subset, so callers live elsewhere.
- Study notes: use this header as the API map for `intel_vdsc.c`; the function names group naturally into capability, config computation, hardware programming, state readout, and bandwidth/prefill support.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vdsc_regs.h`
- Purpose: defines MMIO addresses and bitfield encoders/decoders for DSC/VDSC, DSS joiner control, PPS payload registers, SU parameters, RC thresholds, and RC range parameter registers.
- Important symbols/configuration: `DSS_CTL1/2`, `ICL_PIPE_DSS_CTL1/2`, `DSCA_PPS()/DSCC_PPS()`, `ICL_DSC0/1_PPS()`, `BMG_DSC2_PPS()`, `DSC_PPS0..18_*`, `LNL_DSC*_SU_PARAMETER_SET_0`, and the RC threshold/range register families.
- Dependencies: depends on generic display register helpers/macros from `intel_display_reg_defs.h` such as `_MMIO`, `_MMIO_PIPE`, `REG_FIELD_PREP`, `REG_GENMASK`.
- Integration role: consumed almost entirely by `intel_vdsc.c`; these macros are the hardware contract translating `drm_dsc_config` fields into register images.
- Risks: address computation differs between legacy DSCA/DSCC blocks and per-pipe ICL/BMG blocks; any wrong `pipe - PIPE_B` assumption will misaddress hardware. PPS numbering is sparse (`pps >= 12` offset skip on DSCA/DSCC).
- Study notes: pair this file side-by-side with `intel_dsc_pps_configure()` and `intel_dsc_get_pps_config()`; the mask names line up directly with write/read paths.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vga.c`
- Purpose: manages legacy VGA decode, VGA plane shutdown, IO/MMIO access routing, and VGA arbitration client registration.
- Important symbols/configuration: `intel_vga_disable()`, `intel_vga_read()`, `intel_vga_register()/unregister()`, and helpers around GMCH control, VGA decode detection, PCI IO decode toggling, and arbiter callbacks.
- Dependencies: uses PCI config access, `vgaarb`, raw VGA port I/O (`inb/outb`), display MMIO helpers, and register definitions from `intel_vga_regs.h`. Platform behavior is split heavily by `DISPLAY_VER` and platform flags (`dgfx`, `valleyview`, `cherryview`, etc.).
- Integration role: early display init/sanitize path uses this to neutralize BIOS VGA state so modern KMS paths can run without legacy decode side effects; it also cooperates with multi-GPU VGA arbitration.
- Risks: the code intentionally mixes GPU-local decode control with bridge-level VGA routing. Comments show reboot/hang and bridge-forwarding edge cases; getting the order wrong can break takeover from `vgacon` or cause RMbus no-claim issues.
- Study notes: `intel_vga_disable()` is the core routine. Read it with `intel_vga_set_decode()` to understand how runtime arbitration differs from one-time boot-time cleanup.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vga.h`
- Purpose: small API header for VGA access/control.
- Important symbols/configuration: declares `intel_vga_read()`, `intel_vga_disable()`, and VGA arbiter registration helpers; also declares `intel_vga_reset_io_mem()`.
- Dependencies: only forward-declares `struct intel_display`.
- Integration role: exposes the minimal surface needed by display init/sanitize code.
- Risks: `intel_vga_reset_io_mem()` is declared but not present in the visible implementation, so its definition is elsewhere or pending; that mismatch is worth checking if tracing callers.
- Study notes: use it mainly to locate externally visible VGA lifecycle hooks; most interesting logic lives in `intel_vga.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vga_regs.h`
- Purpose: register and bitfield definitions for VGA control registers on legacy, VLV/CHV, and CPU display blocks.
- Important symbols/configuration: `VGACNTRL`, `VLV_VGACNTRL`, `CPU_VGACNTRL`, `VGA_DISP_DISABLE`, pipe select masks, palette/border/centering bits, throttling masks.
- Dependencies: relies on register helper macros from `intel_display_reg_defs.h`.
- Integration role: primarily used by `intel_vga.c` to read pipe ownership and force VGA plane disable.
- Risks: many bits are generation-specific (`pre-ilk`, `pre-ivb`, `chv`, `ilk+`); misuse across generations would silently program unrelated functionality.
- Study notes: only a small subset is actively used in the visible code (`VGA_DISP_DISABLE`, pipe-select bits), but the extra definitions suggest this header also supports broader VGA debug/sanitize code outside this subset.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vrr.c`
- Purpose: implements Variable Refresh Rate timing computation, guardband calculation, transcoder programming, push handling, state readback, and newer DC-balance support.
- Important symbols/configuration: `intel_vrr_is_capable()`, `intel_vrr_compute_config()`, `intel_vrr_compute_guardband()`, `intel_vrr_set_transcoder_timings()`, `intel_vrr_enable()/disable()`, `intel_vrr_send_push()`, `intel_vrr_get_config()`, and the DC-balance helpers. CMRR scaffolding exists but is effectively disabled by `if (!HAS_CMRR(display) || true)`.
- Dependencies: uses connector/DP capability helpers, DMC hooks, PSR/ALPM guardband contributors, DSB writes, watermark/prefill logic (`skl_prefill*`, `skl_watermark_max_latency()`), and VRR register definitions from `intel_vrr_regs.h`.
- Integration role: bridges mode negotiation and runtime flip signaling. It computes `crtc_state->vrr.*`, programs transcoder registers, interacts with DP/eDP adaptive-sync transport timing, and coordinates with PSR/frame-change paths.
- Risks: behavior changes notably on “always use VRR timing generator” platforms (`DISPLAY_VER >= 30`), on pre-v13 latency-adjusted hardware, and when joiners are present. There are several TODO/FIXME notes around joiner sequencing, HDMI optimized guardbands, and CMRR semantics.
- Study notes: follow three layers separately: capability gating, timing/guardband computation, and runtime control (`TRANS_PUSH`, enable/disable, readback). The conversion helpers between guardband and pipeline-full are key for pre-v13 hardware.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vrr.h`
- Purpose: exported VRR API for atomic check/commit and debug/state paths.
- Important symbols/configuration: declarations cover capability checks, config/guardband computation, transcoder programming, enable/disable, push signaling, state readout, fixed-RR handling, and DC-balance window queries.
- Dependencies: forward-declares atomic state, connector, crtc, dsb, and display types.
- Integration role: provides the control surface other display units use to prepare VRR state and synchronize flips.
- Risks: the header exposes many state-inspection helpers, so stale assumptions about when `crtc_state->vrr` is populated versus read from hardware can matter to callers.
- Study notes: the API groups cleanly into check-time (`compute_*`), commit-time (`*_enable`, `*_disable`, `send_push`), and debug/readback (`get_config`, safe-window helpers).

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_vrr_regs.h`
- Purpose: MMIO definitions for VRR/CMRR/transcoder push and DC-balance control/status registers.
- Important symbols/configuration: `TRANS_VRR_CTL`, `TRANS_VRR_VMAX/VMIN/FLIPLINE`, `TRANS_VRR_STATUS`, `TRANS_PUSH`, `TRANS_VRR_VSYNC`, `EMP_AS_SDP_TL`, `TRANS_CMRR_*`, and the DCB register families (`TRANS_VRR_DCB_*`, `PIPEDMC` consumers referenced from C code).
- Dependencies: uses `intel_display_reg_defs.h` helpers like `_MMIO_TRANS2`, `REG_FIELD_PREP`, and masks.
- Integration role: direct hardware contract for `intel_vrr.c`; especially important for packing guardband/pipeline-full, live-status polling, and adaptive-sync transport timing.
- Risks: macros mix display-version-generic names with platform-specific semantics; eg. `VRR_CTL_FLIP_LINE_EN` and guardband fields mean different programming models depending on generation.
- Study notes: `TRANS_VRR_CTL` is the anchor register. From there, map each bit to `trans_vrr_ctl()` and the enable/disable paths in `intel_vrr.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_wm.c`
- Purpose: front-end wrapper and debugfs support for display watermark management across old (`i9xx`) and newer (`skl`) platforms.
- Important symbols/configuration: `intel_update_watermarks()`, `intel_wm_compute()`, `intel_initial_watermarks()`, `intel_atomic_update_watermarks()`, `intel_compute_global_watermarks()`, `intel_wm_plane_visible()`, `intel_print_wm_latency()`, `intel_wm_init()`, and the debugfs latency files.
- Dependencies: dispatches almost everything through `display->funcs.wm`; uses `skl_wm_init()`, `i9xx_wm_init()`, and `skl_watermark_debugfs_register()`. Debugfs paths rely on seq_file and DRM modeset locking.
- Integration role: this file is the common entry point that hides per-generation watermark backends and exposes manual latency override/debug hooks.
- Risks: latency units differ by generation and level, and writable debugfs lets users override the live latency tables directly. `intel_wm_plane_visible()` intentionally treats cursor visibility specially to work around watermark limitations.
- Study notes: the wrapper functions are thin; the most informative parts are the latency conversion comments and the debugfs write path, which show what mutable state exists in `display->wm`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_wm.h`
- Purpose: public watermark-management API header.
- Important symbols/configuration: declares update/compute/init/sanitize/debugfs helpers and `intel_wm_plane_visible()`.
- Dependencies: forward-declares atomic/crtc/plane/display state types.
- Integration role: glue layer between higher-level display sequencing and backend watermark implementations.
- Risks: none in the header itself beyond exposing a thin abstraction whose real semantics depend on `display->funcs.wm`.
- Study notes: treat it as the service boundary; all generation-specific details are intentionally behind function pointers.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_wm_types.h`
- Purpose: shared data types for watermark computations and DDB bookkeeping.
- Important symbols/configuration: `ilk_wm_values`, `g4x_pipe_wm`, `g4x_sr_wm`, `vlv_wm_values`, `g4x_wm_values`, `skl_ddb_entry`, plus inline helpers `skl_ddb_entry_size()` and `skl_ddb_entry_equal()`.
- Dependencies: includes `intel_display_limits.h` for `I915_MAX_PLANES`.
- Integration role: common struct vocabulary for platform-specific watermark code; encapsulates the computed values later programmed into hardware.
- Risks: these structs encode platform-specific layouts directly, so cross-generation reuse must be deliberate. `skl_ddb_entry` treats `end` as exclusive, which is easy to misuse.
- Study notes: the file is mostly passive data layout; the two inline helpers reveal the intended DDB semantics.

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_prefill.c`
- Purpose: computes prefill requirements in fixed-point scanlines for Skylake-style pipelines, combining frame-start delay, translation latency, DSC cost, scaler cost, watermark cost, and CDCLK adjustment.
- Important symbols/configuration: `skl_prefill_init_worst()`, `skl_prefill_init()`, `skl_prefill_min_guardband()`, `skl_prefill_vblank_too_short()`, `skl_prefill_min_cdclk()`. Internal helpers operate in `.16` scanline units.
- Dependencies: pulls in CDCLK helpers, vblank timing, VDSC prefill contribution, scaler prefill contributions, and watermark prefill helpers.
- Integration role: feeds guardband/CDCLK decisions for VRR and possibly other timing-sensitive checks; it is the quantitative bridge between per-block latency models and whole-pipeline vblank budgeting.
- Risks: several contributors are approximations. `prefill.fixed` hardcodes “20 usec for translation walks/etc.” and trusts subordinate helpers for worst-case scaling; any underestimation impacts guardband safety.
- Study notes: understand the accumulation order: DSC -> second scaler adjustment -> second scaler -> first scaler adjustment -> first scaler -> WM0 -> CDCLK adjustment -> fixed latency.

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_prefill.h`
- Purpose: API and context structure for prefill calculations.
- Important symbols/configuration: `struct skl_prefill_ctx` splits `.16 scanline` prefill terms from `.16 adjustment factors`; exports initialization plus minimum-guardband/CDCLK and vblank-shortness queries.
- Dependencies: only forward-declares `intel_crtc_state`.
- Integration role: shared context container used by VRR guardband code and potentially watermark/CDCLK decision logic.
- Risks: callers must respect the fixed-point convention; values are not plain integers.
- Study notes: the struct layout mirrors the computation stages in `skl_prefill.c`, which makes it useful for debugging intermediate terms.

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_scaler.c`
- Purpose: manages scaler requirement staging, validation, allocation, hardware programming, detachment, state readout, CASF interaction, and scaler-related prefill estimates.
- Important symbols/configuration: `skl_update_scaler_crtc()`, `skl_update_scaler_plane()`, `intel_atomic_setup_scalers()`, `skl_pfit_enable()`, `skl_program_plane_scaler()`, `skl_detach_scalers()`, `skl_scaler_get_config()`, `skl_scaler_mode_valid()`, plus prefill helpers and scaling limit helpers. `skl_scaler_calc_phase()` encodes the key phase math.
- Dependencies: uses DRM rect scaling math, framebuffer format helpers, display WA hooks, CASF support, DSB/MMIO register programming, and plane/crtc state tracking. Generation-specific behavior is pervasive.
- Integration role: central scaler allocator/programmer in the atomic pipeline. It converts staged “needs scaler” marks into concrete scaler IDs/modes, then programs either plane scalers or pipe/pfit scalers during commit.
- Risks: multiple TODO/FIXME notes show incomplete modeling: HQ-vs-dynamic mode selection, exact downscale limits, prefill adjustments based on actual assigned scaler factors, and interlace restrictions. Allocation must also avoid conflicting with CASF’s need for scaler 1.
- Study notes: read in phases: requirement staging (`skl_update_scaler*`) -> assignment (`intel_atomic_setup_scalers`) -> programming (`skl_program_plane_scaler`, `skl_pfit_enable`) -> teardown/readback. The distinction between staged state and actual register updates is important.

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_scaler.h`
- Purpose: exported scaler API for atomic check/commit, panel fitting, CASF, config readout, and prefill/bounds helpers.
- Important symbols/configuration: declarations cover scaler staging, assignment, programming, disable/readback, mode validation, ECC masking on ADL, and max-scale/prefill queries.
- Dependencies: forward-declares display, atomic, crtc, plane, dsb, and output-format types.
- Integration role: exposes the scaler subsystem to the rest of the display pipeline.
- Risks: the header includes both core lifecycle APIs and heuristic helpers (prefill/max-scale), so callers need to know whether they are operating before or after scaler allocation.
- Study notes: the function naming is consistent: `update_` stages requests, `setup_`/`program_` binds hardware, `get_config` reads back, and the `prefill_`/`max_` helpers support timing and validation logic.
