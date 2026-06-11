## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crtc_state_dump.c`
- Purpose: debug-only pretty-printer for `intel_crtc_state`, dumping mode timing, link parameters, output formats, infoframes, VRR/PSR/DSC state, CSC/LUT state, and per-plane state.
- Important symbols: `intel_crtc_state_dump()` is the main entry point; helpers include `intel_dump_crtc_timings()`, `intel_dump_m_n_config()`, `intel_dump_infoframe()`, `intel_dump_plane_state()`, `ilk_dump_csc()`, `vlv_dump_csc()`, and `intel_output_format_name()`.
- Configuration/details: output is gated by `drm_debug_enabled(DRM_UT_KMS)` and uses `drm_dbg_printer()`. `snprintf_output_types()` decodes the `output_types` bitmask using `output_type_str[]`; `output_format_str[]` maps `enum intel_output_format`.
- Dependencies: DRM mode/ELD/infoframe logging, i915 display state types, HDMI infoframe enable helpers, VRR helpers (`intel_vrr_*`), DSC dump (`intel_vdsc_state_dump()`), DPLL dump, and atomic plane iteration via `for_each_new_intel_plane_in_state`.
- Integration role: this is observability glue for the display pipeline; it does not change hardware state but is a dense reference for how `intel_crtc_state` fields relate to link training, transcoder selection, pfit, color pipeline, and plane visibility.
- Risks: it only dumps planes when a non-NULL atomic `state` is supplied; unknown `output_types` bits trigger `WARN_ON_ONCE`; gamut metadata currently logs `infoframes.drm`, so consumers should check whether that reuse is intentional.
- Study notes: this file is a good index of what i915 considers part of “complete CRTC state”; use it to discover field names and subsystem boundaries before tracing actual programming code.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crtc_state_dump.h`
- Purpose: public declarations for the CRTC-state dump helper and output-format name helper.
- Important symbols: `intel_crtc_state_dump()` and `intel_output_format_name()`.
- Dependencies: only forward declarations for `intel_crtc_state`, `intel_atomic_state`, and `enum intel_output_format`, keeping callers lightweight.
- Integration role: lets other display code emit standardized debug dumps without pulling in the large implementation unit.
- Risks: include guard comment ends with `__INTEL_CRTC_STATE_H__`, which does not match the actual guard name; harmless, but a small maintenance inconsistency.
- Study notes: this header confirms the dump facility is intentionally reusable outside the defining C file.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cursor.c`
- Purpose: Intel cursor plane implementation across multiple generations, including state checking, fast legacy updates, hardware programming, watermark programming, and plane creation.
- Important symbols: validation path `intel_check_cursor()`, gen-specific checks `i845_check_cursor()`/`i9xx_check_cursor()`, hardware arm paths `i845_cursor_update_arm()`/`i9xx_cursor_update_arm()`, PSR2 selective-fetch helpers, fastpath `intel_legacy_cursor_update()`, and factory `intel_cursor_plane_create()`.
- Configuration/details: only `DRM_FORMAT_ARGB8888` is supported (`intel_cursor_formats[]`); cursor size/alignment/stride rules vary by platform; rotation support is limited to `0` and `180` on newer gens; mode-config cursor bounds are set in `intel_cursor_mode_config_init()`.
- Dependencies: DRM atomic helpers/UAPI, framebuffer pin/unpin helpers, plane helpers, PSR/vblank logic, MMIO register definitions from `intel_cursor_regs.h`, watermark data (`skl_watermark.h`), and frontbuffer tracking.
- Integration role: this is the cursor-specific bridge between DRM plane state and hardware cursor registers. It also exposes legacy `.update_plane` behavior via `intel_legacy_cursor_update()`, including an optimized async-style path that bypasses full atomic commits when safe.
- Risks: heavy platform branching means behavior depends on display generation; fastpath is narrowly allowed and falls back for modesets/fastsets/joiner/shape changes; selective-fetch workarounds (`wa_16021440873`) and CHV pipe-C edge restrictions indicate hardware fragility around cursor movement.
- Study notes: the split between generic cursor validation and gen-specific control word generation is useful; trace `plane_state->ctl`, `plane_state->surf`, and `intel_cursor_position()` to understand what finally reaches MMIO.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cursor.h`
- Purpose: cursor-plane public interface for creation, delayed unpin work, and mode-config initialization.
- Important symbols: `intel_cursor_plane_create()`, `intel_cursor_unpin_work()`, `intel_cursor_mode_config_init()`.
- Dependencies: forward declarations only, keeping call sites decoupled from cursor implementation details.
- Integration role: used by display bring-up and plane management code to instantiate cursor planes and configure cursor size limits.
- Risks: minimal; this header is a thin API surface.
- Study notes: the exported surface is intentionally small, so most cursor behavior is internal to `intel_cursor.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cursor_regs.h`
- Purpose: MMIO register and bitfield definitions for Intel cursor control across old and new cursor hardware.
- Important symbols: `CURCNTR`, `CURBASE`, `CURPOS`, `CURSIZE`, `CUR_FBC_CTL`, `CURSURFLIVE`, cursor mode bits (`CURSOR_*`, `MCURSOR_*`), cursor watermark registers (`CUR_WM*`), DDB buffer config (`CUR_BUF_CFG`), and PSR2 selective-fetch control (`SEL_FETCH_CUR_CTL`).
- Configuration/details: distinguishes “old style” desktop 8xx cursor encoding from newer `MCURSOR_*` modes; includes field builders for position sign/magnitude, size, FBC height, and watermark fields.
- Dependencies: relies on shared register-definition macros from `intel_display_reg_defs.h`.
- Integration role: ABI-like contract between cursor software and display hardware; `intel_cursor.c` builds control words with these macros and writes them through `intel_de_*`.
- Risks: many fields are generation-specific but live in one header, so misuse outside the correct platform path would silently program wrong values.
- Study notes: read this alongside `i845_cursor_ctl*()` and `i9xx_cursor_ctl*()` to map software policy to exact register encoding.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cx0_phy.c`
- Purpose: control logic for CX0 display PHYs (C10/C20) on newer Intel platforms, covering message-bus access, PHY register read/write/reset, PLL table selection/calculation, signal-level programming, enable/disable sequences, TBT clock handling, powerdown sequencing, hardware state readout, comparison, and verification.
- Important symbols: low-level bus helpers `intel_cx0_read()/write()/rmw()/wait_for_ack()/bus_reset()`, transaction guards `intel_cx0_phy_transaction_begin()/end()`, PHY classification `intel_encoder_is_c10phy()`, signal programming `intel_cx0_phy_set_signal_levels()`, PLL-state builders `intel_c10pll_calc_state()` / `intel_c20pll_calc_state()` / `intel_cx0pll_calc_state()`, enable/disable paths `intel_cx0pll_enable()` / `intel_cx0pll_disable()`, readout `intel_cx0pll_readout_hw_state()`, comparison `intel_cx0pll_compare_hw_state()`, and table verification `intel_cx0pll_verify_plls()`.
- Configuration/details: the file embeds large precomputed PLL tables for DP/eDP/HDMI and for multiple platform families; C10 uses byte-addressed VDR registers and optional SNPS HDMI fallback calculation, while C20 uses context SRAM plus VDR rate/custom-width fields. SSC handling is partly table-driven and partly read from panel/port state.
- Dependencies: DRM logging, many i915 display subsystems (`intel_dp`, `intel_hdmi`, `intel_ddi_buf_trans`, `intel_tc`, `intel_psr`, `intel_dpll`, `intel_panel`, `intel_alpm`, `intel_snps_hdmi_pll`), and MMIO fields from `intel_cx0_phy_regs.h`.
- Integration role: this is the core programming layer for modern dedicated display PHY PLLs and per-lane analog state. It sits below encoder/crtc policy and above raw register definitions, translating desired `intel_crtc_state` link settings into PHY programming sequences with power-domain, PSR, and Type-C ownership rules.
- Risks: correctness depends on strict sequencing and platform checks; many paths assume PSR/DC-off coordination, lane ownership, and alt-mode state are correct before touching msgbus. Several comments call out workarounds, retries, and FIXME/TODO areas, which suggests unstable hardware behaviors and incomplete abstraction.
- Study notes: separate the file mentally into four blocks: msgbus transport, PLL tables/calculation, enable/disable sequencing, and debug/verification. The table-selection helpers and `intel_program_port_clock_ctl()` are the main bridge between logical link rate and actual PHY state.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cx0_phy.h`
- Purpose: public API for CX0 PHY operations, PLL control/readout, message-bus access helpers, signal programming, and TBT-specific helpers.
- Important symbols: `MB_WRITE_COMMITTED` / `MB_WRITE_UNCOMMITTED`, `intel_cx0pll_calc_state()`, `intel_cx0pll_readout_hw_state()`, `intel_cx0pll_dump_hw_state()`, `intel_cx0_phy_set_signal_levels()`, `intel_cx0_powerdown_change_sequence()`, `intel_mtl_tbt_*` helpers, `intel_cx0_pll_power_save_wa()`, and `intel_lnl_mac_transmit_lfps()`.
- Dependencies: forward declarations for encoder/display/PLL state types; consumers avoid including the large implementation.
- Integration role: this is the integration seam for encoder, DPLL, and link-training code that needs CX0-specific behavior.
- Risks: there are duplicate declarations for `intel_mtl_pll_disable_clock()`, and declarations for `intel_mtl_tbt_pll_enable()` / `intel_mtl_tbt_pll_disable()` are visible here but not implemented in the provided C file.
- Study notes: the header surface shows what the rest of i915 treats as “PHY services” versus internal implementation details.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cx0_phy_regs.h`
- Purpose: register map and field definitions for CX0 PHY MMIO and internal PHY register programming, including msgbus transport, buffer/power/clock control, C10 VDR registers, C20 SRAM/VDR registers, and computed-PLL constants.
- Important symbols: `XELPDP_PORT_*` msgbus/power/clock registers, timeout constants, `PHY_C10_VDR_*`, `PHY_C20_*`, context SRAM address macros (`PHY_C20_A_*`, `PHY_C20_B_*`), and PLL field builders such as `MPLL_TX_CLK_DIV`, `MPLL_MULTIPLIER`, `PHY_C20_DP_RATE`.
- Configuration/details: register address selection depends on port class and display version through wrappers like `__xe2lpd_port_idx()` and `XELPDP_*()` macros; C20 address macros differ between MTL and XE2HPD.
- Dependencies: shared display limits/register-definition infrastructure from `intel_display_limits.h` and `intel_display_reg_defs.h`.
- Integration role: the entire `intel_cx0_phy.c` implementation is encoded against this header; it effectively defines the ABI between software sequences and PHY hardware layout.
- Risks: many macros encode generation-conditional register layouts and address arithmetic; mistakes in port-index selection or family-specific SRAM addresses would be difficult to diagnose from higher layers.
- Study notes: use this as a glossary when reading the enable sequence in `intel_cx0_phy.c`; the power-state and request/ack macros make the sequencing much easier to follow.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dbuf_bw.c`
- Purpose: tracks per-pipe DBUF bandwidth usage as a global atomic state object and derives the minimum CDCLK requirement implied by plane bandwidth distribution.
- Important symbols: internal state structs `intel_dbuf_bw` and `intel_dbuf_bw_state`, state accessors `intel_atomic_get_*_dbuf_bw_state()`, bandwidth builders `skl_plane_calc_dbuf_bw()` / `skl_crtc_calc_dbuf_bw()`, decision helpers `intel_dbuf_bw_changed()` / `intel_dbuf_bw_state_changed()`, policy functions `intel_dbuf_bw_min_cdclk()` and `intel_dbuf_bw_calc_min_cdclk()`, plus init/update hooks.
- Configuration/details: only active on `DISPLAY_VER >= 9`; cursors are explicitly ignored in bandwidth accounting; pre-gen11 platforms also account `plane_ddb_y[]`.
- Dependencies: DRM printing, display core/types, Skylake watermark/DDB helpers, and the global atomic object framework (`intel_global_state`, `intel_atomic_global_obj_init`, `intel_atomic_lock_global_state`).
- Integration role: this is a shared resource model feeding CDCLK decisions during atomic commits. It converts per-plane data rates and DDB slice placement into a conservative “maximum DBUF bandwidth” estimate and asks CDCLK code to react when the estimate changes.
- Risks: the model is intentionally conservative and assumes equal arbiter share per plane; if that assumption is too loose or too strict, CDCLK decisions may be suboptimal. Non-atomic disable path manually zeroes state, so callers must keep that in sync with actual modeset flows.
- Study notes: the key conceptual link is `plane_ddb` slice occupancy plus `data_rate[plane_id]` leading to a per-slice max, then multiplied by active-plane count to derive a total bandwidth ceiling.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dbuf_bw.h`
- Purpose: public declarations for DBUF-bandwidth global-state access, initialization, CDCLK calculation, and hardware-state synchronization helpers.
- Important symbols: `intel_dbuf_bw_init()`, `intel_dbuf_bw_calc_min_cdclk()`, `intel_dbuf_bw_min_cdclk()`, `intel_dbuf_bw_update_hw_state()`, `intel_dbuf_bw_crtc_disable_noatomic()`, and the state accessor helpers.
- Dependencies: includes `<drm/drm_atomic.h>` and forward-declares i915 types.
- Integration role: exposes the DBUF-bandwidth model to atomic/CDCLK/display management code without leaking internal struct layout.
- Risks: no direct risks visible; the real complexity is in the C implementation.
- Study notes: the API shape makes clear this subsystem is global-state-oriented rather than per-CRTC standalone logic.
