## `sources/bpf-next/drivers/gpu/drm/i915/display/dvo_ns2501.c`
- Purpose: DVO/I2C driver for the National Semiconductor `NS2501` panel/scaler chip, with most programming based on reverse engineering rather than a full public datasheet.
- Important symbols: large register map (`NS2501_REG*`, `NS2501_C0_*`, scaler/PLL/window registers), `struct ns2501_configuration`, `ns2501_modes[]` for exactly three hard-coded timings, `mode_agnostic_values[]`, `regs_init[]`, and `ns2501_ops`.
- Behavior: `ns2501_init()` probes low VID/DID bytes only; `ns2501_mode_valid()` accepts only `640x480@25.175`, `800x600@40`, and `1024x768@65`; `ns2501_mode_set()` pushes an initialization sequence, common magic values, then mode-specific PLL/scaler/window state.
- Dependencies: `intel_dvo_device`, Linux I2C (`i2c_transfer`), DRM logging, sleeps/delays, kernel alloc/free.
- Integration role: plugs into the legacy i915 DVO backend through `const struct intel_dvo_dev_ops ns2501_ops`; `ns2501_dpms()` depends on `ns2501_priv.conf` set by `mode_set()`.
- Risks: magic register values are only partially understood; most writes ignore failure returns; detection assumes the chip PLL is already alive; `dpms()` dereferences `ns->conf` without a local guard; connector detection is forced to connected.
- Study notes: the comments are unusually valuable here because they document inferred semantics for scaler, PLL, sync, dithering, and backlight control registers that are not obvious from the code alone.

## `sources/bpf-next/drivers/gpu/drm/i915/display/dvo_sil164.c`
- Purpose: DVO driver for the Silicon Image `SIL164` TMDS transmitter on the Intel DVO bus.
- Important symbols: register/bit definitions for ID, power, sync, hotplug, PLL filter (`SIL164_REG8/9/C`), `struct sil164_priv`, I2C helpers, `sil164_dump_regs()`, and `sil164_ops`.
- Behavior: `sil164_init()` probes low VID/DID bytes; `sil164_detect()` uses `SIL164_9_HTPLG`; `sil164_mode_valid()` accepts everything; `sil164_mode_set()` only writes a minimal control setup instead of per-mode timing programming.
- Dependencies: same DVO/I2C/DRM stack as the NS2501 driver; no local timing tables.
- Integration role: lightweight DVO encoder backend that relies on external mode setup already being sufficient for this transmitter.
- Risks: no detailed mode validation, minimal programming, and only low-byte ID checking; `dpms()`/`get_hw_state()` treat `SIL164_8_PD` as the live power bit, so semantics depend on the chip definition being correct.
- Study notes: compared with `dvo_ns2501.c`, this driver is much closer to a plain TMDS bridge with little internal state and almost no reverse-engineered tuning.

## `sources/bpf-next/drivers/gpu/drm/i915/display/dvo_tfp410.c`
- Purpose: DVO driver for the TI `TFP410` TMDS transmitter.
- Important symbols: register map from the datasheet (`TFP410_CTL_*`, DE timing registers), `tfp410_getid()` for 16-bit ID fetches, dump support, and `tfp410_ops`.
- Behavior: `tfp410_init()` verifies full 16-bit VID and DID, `tfp410_detect()` uses receiver-sense (`TFP410_CTL_2_RSEN`), `tfp410_mode_valid()` accepts all modes, and `tfp410_mode_set()` intentionally does nothing.
- Dependencies: `intel_dvo_device`, I2C transfer helpers, DRM logging.
- Integration role: another legacy DVO backend, even thinner than `sil164`, mostly providing probe/power/detect hooks and register dump support.
- Risks: no mode programming means success depends on platform-side defaults or firmware state; DPMS toggles only `TFP410_CTL_1_PD`; no retry/error escalation beyond debug logs.
- Study notes: the 16-bit `tfp410_getid()` is the main structural difference from `sil164`; otherwise the implementation is intentionally minimal.

## `sources/bpf-next/drivers/gpu/drm/i915/display/g4x_dp.c`
- Purpose: Main DisplayPort/eDP implementation for pre-DDI Intel platforms (`G4x`, `ILK`, `SNB`, `IVB`, `VLV`, `CHV`), covering clock selection, register programming, enable/disable sequencing, link training hooks, audio, hotplug, and encoder construction.
- Important symbols/configuration: platform DPLL tables (`g4x_dpll`, `pch_dpll`, `vlv_dpll`, `chv_dpll`), `vlv_get_dpll()`, `intel_dp_prepare()`, `ilk_edp_pll_on/off()`, `g4x_dp_port_enabled()`, `intel_dp_get_config()`, `intel_enable_dp()/intel_disable_dp()`, per-platform link-train setters, per-platform signal level programming, hotplug helpers, and `g4x_dp_init()`.
- Dependencies: extensive coupling to the i915 display stack: register access (`intel_de_*`), power domains/PPS, AUX/link training, PHY helpers, audio, hotplug, backlight, transcoder state, VBT lookup, connector allocation, and encoder lifecycle helpers.
- Integration role: this is the platform-specific glue that instantiates a DP encoder and binds the right callbacks for each hardware family. `g4x_dp_init()` selects platform-specific `pre_enable/enable/post_disable`, signal-level logic, max voltage/pre-emphasis limits, hotplug live-state source, and AUX channel.
- Risks: heavy platform branching means sequence bugs are easy to introduce; some paths rely on hardware workarounds and exact ordering/delays; DP register field meanings differ between CPU/PCH generations; wrong pipe/port routing can cause underruns or training failure.
- Study notes: read this in layers: 1. DPLL choice, 2. DP register composition in `intel_dp_prepare()`, 3. enable/disable sequencing, 4. training/signal-level backend selection in `g4x_dp_init()`. The file is effectively a dispatch hub for older DP hardware generations.

## `sources/bpf-next/drivers/gpu/drm/i915/display/g4x_dp.h`
- Purpose: public interface for the G4x-era DP implementation.
- Important symbols: declarations for `vlv_get_dpll()`, `g4x_dp_port_enabled()`, and `g4x_dp_init()`.
- Dependencies: `i915_reg_t`, forward declarations for display/encoder/pipe types, and the `I915` build guard pattern.
- Integration role: allows the rest of the driver to call DP helpers when `I915` is enabled, while providing harmless stubbed inline fallbacks otherwise.
- Risks: the non-`I915` stubs intentionally discard real behavior; callers must not assume these helpers exist outside the full driver build.
- Study notes: minimal header, mostly useful for mapping external entry points back to `g4x_dp.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/g4x_hdmi.c`
- Purpose: HDMI support for the same pre-DDI platform family as `g4x_dp.c`, including mode preparation, infoframes/audio, hotplug, port enable/disable sequencing, and encoder setup.
- Important symbols/configuration: `intel_hdmi_prepare()`, `g4x_compute_has_hdmi_sink()`, `g4x_hdmi_compute_config()`, `intel_hdmi_get_config()`, platform-specific enable paths (`g4x`, `ibx`, `cpt`, `vlv`, `chv`), audio enable/disable helpers, `g4x_hdmi_connector_atomic_check()`, and `g4x_hdmi_init()`.
- Dependencies: HDMI/SDVO register helpers, audio codec hooks, atomic state helpers, hotplug, infoframe programming, PHY setup for VLV/CHV, and dual-mode DP++ TMDS switching.
- Integration role: creates and wires an HDMI encoder/connector, selecting different sequences for GMCH, IBX/CPT PCH split, and VLV/CHV PHY-backed platforms.
- Risks: many platform-specific workarounds are sequence-sensitive; on `g4x` only one HDMI port can send infoframes/audio at once, so connector atomic check forcibly broadens the atomic state; some disable hooks are split between `disable` and `post_disable`, depending on PCH generation.
- Study notes: the `g4x` single-HDMI-infoframe limitation is the most non-obvious policy in this file and drives both compute-time sink selection and atomic-state expansion.

## `sources/bpf-next/drivers/gpu/drm/i915/display/g4x_hdmi.h`
- Purpose: public declarations for the G4x-era HDMI module.
- Important symbols: `g4x_hdmi_init()` and `g4x_hdmi_connector_atomic_check()`.
- Dependencies: forward declarations and `i915_reg_t`, with `#ifdef I915` stubs matching the rest of the display headers.
- Integration role: narrow interface used by broader display initialization and atomic-check code.
- Risks: stubbed fallback behavior can hide mistakes if compiled outside normal i915 configuration.
- Study notes: the header reflects that almost all interesting HDMI logic is intentionally kept private to `g4x_hdmi.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/hsw_ips.c`
- Purpose: manages Haswell/Broadwell IPS (panel self-refresh-like power saving feature named IPS here) enable/disable policy, state tracking, config computation, and debugfs exposure.
- Important symbols/configuration: `hsw_ips_enable()`, `hsw_ips_disable()`, `hsw_ips_pre_update()/post_update()`, `hsw_crtc_supports_ips()`, `hsw_ips_min_cdclk()`, `hsw_ips_compute_config()`, `hsw_ips_get_config()`, and debugfs nodes `i915_ips_false_color` / `i915_ips_status`.
- Dependencies: display register access, PCODE mailbox writes on Broadwell, atomic CRTC state helpers, color/gamma state checks, RPM/debugfs, and platform capability macros.
- Integration role: hooks into the atomic update flow so IPS is disabled before risky state changes and re-enabled afterward; also participates in mode validation by computing IPS eligibility from bpp, cdclk, active planes, CRC use, and kernel parameter state.
- Risks: behavior differs materially between Haswell and Broadwell because Broadwell IPS state is not reliably readable; comments document specific workarounds around split gamma and PCODE timing; enabling requires an already-active non-cursor plane and vblank timing assumptions.
- Study notes: key policy point is that `ips_enabled` in the CRTC state is both a desired-state decision and, on some platforms, a synthetic reconstruction of hardware state rather than a direct register read.

## `sources/bpf-next/drivers/gpu/drm/i915/display/hsw_ips.h`
- Purpose: exported interface for IPS support on Haswell/Broadwell-era display pipelines.
- Important symbols: disable/update/config/debugfs entry points and `hsw_crtc_supports_ips()`.
- Dependencies: forward declarations only; same `#ifdef I915` stub pattern as nearby headers.
- Integration role: lets the atomic/display code call IPS helpers without pulling in implementation details.
- Risks: no local validation; stubs return neutral values when `I915` is not built.
- Study notes: use this header to locate all IPS touchpoints in the rest of the display pipeline.

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_display_sr.c`
- Purpose: save/restore of selected legacy display state across suspend/resume or similar restore paths for older i9xx-era display blocks.
- Important symbols/configuration: `i9xx_display_save_swf()`, `i9xx_display_restore_swf()`, `i9xx_display_sr_save()`, `i9xx_display_sr_restore()`, and saved fields in `display->restore` such as `saveSWF*`, `saveDSPARB`, `saveGCDGMBUS`.
- Dependencies: MMIO register access, PCI config space access (`GCDGMBUS`), display-version/platform checks, and scratch/arbitration register macros from included headers.
- Integration role: centralizes restoration of scratch firmware registers and display arbitration settings for old GMCH/display generations.
- Risks: logic is tightly keyed to `DISPLAY_VER()` and `mobile`/`HAS_GMCH()` distinctions; only a narrow subset of state is preserved here, so callers must handle the rest elsewhere.
- Study notes: the scratch-register loop bounds change by platform generation, which is the main thing to verify if this code is ever modified.

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_display_sr.h`
- Purpose: declarations for legacy display save/restore helpers.
- Important symbols: `i9xx_display_sr_save()` and `i9xx_display_sr_restore()`.
- Dependencies: forward declaration of `struct intel_display`.
- Integration role: thin header used by suspend/resume or display restore code paths.
- Risks: none locally beyond being a narrow API surface for version-specific restore logic.
- Study notes: intentionally simple; the implementation file contains all behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_plane.c`
- Purpose: primary-plane implementation for pre-SKL Intel display engines, covering format support, surface validation, register programming, async flips, initial state readout, and plane object construction.
- Important symbols/configuration: platform-specific format lists (`i8xx_primary_formats`, `ivb_primary_formats`, `i965_primary_formats`, `vlv_primary_formats`), modifier support checks, `i9xx_plane_ctl()`, `i9xx_check_plane_surface()`, `i9xx_plane_check()`, update/disable paths, async flip handlers, stride/alignment calculators, `intel_primary_plane_create()`, and initial state helpers `i9xx_get_initial_plane_config()` / `i9xx_fixup_initial_plane_config()`.
- Dependencies: broad integration with framebuffer helpers, plane/core atomic helpers, MMIO access, FBC, frontbuffer tracking, sprite/clipping helpers, VT-d workaround detection, IRQ flip-done plumbing, and format/modifier metadata.
- Integration role: constructs the DRM primary plane object and fills the platform-specific function table for register programming, alignment/stride rules, async flips, state capture, and error capture.
- Risks: many hardware-generation quirks are encoded as branching policy: tiled-surface offset adjustment, 64bpp width limits, rotation/reflection special cases, FBC plane-to-pipe remapping on gen2/3, and async-flip restrictions to X-tiled surfaces. Small changes can easily break only one generation.
- Study notes: `intel_primary_plane_create()` is the map of capabilities; `i9xx_check_plane_surface()` is the main validation path; `i9xx_plane_update_arm()` shows the actual register programming model.

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_plane.h`
- Purpose: external interface for i9xx primary-plane helpers.
- Important symbols: `i965_plane_max_stride()`, `vlv_plane_min_alignment()`, `i9xx_check_plane_surface()`, `i965_plane_surf_offset()`, `intel_primary_plane_create()`, `i9xx_get_initial_plane_config()`, `i9xx_fixup_initial_plane_config()`.
- Dependencies: forward declarations for plane/crtc/framebuffer/display types; `#ifdef I915` stubs.
- Integration role: exposes the parts of `i9xx_plane.c` reused by other display code while hiding the internal register programming helpers.
- Risks: the fallback stub for `i965_plane_max_stride()` uses a different parameter type name (`u32 pixel_format`) than the real declaration; harmless as a separate build path but worth noticing.
- Study notes: there is also a visible typo in `vlv_plane_min_alignment()`’s header declaration parameter name (`colot_plane`), which does not affect ABI but is a maintenance smell.

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_plane_regs.h`
- Purpose: register and bitfield definitions for i9xx-family primary plane programming.
- Important symbols/configuration: register address macros for control, address/surface, stride, position, size, tile/linear offsets, live-surface state, CHV `PRIM*` registers, and all related control bits such as `DISP_ENABLE`, format encodings, tiling, async flip, rotation, mirror, gamma/CSC, and field-prep helpers.
- Dependencies: `intel_display_reg_defs.h` for `_MMIO_*`, `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP`.
- Integration role: this header is the hardware contract consumed heavily by `i9xx_plane.c` for both programming and state readout.
- Risks: bit positions intentionally alias across generations/features (`DISP_ROTATE_180` vs `DISP_ALPHA_TRANS_ENABLE`, `DISP_PIPE_CSC_ENABLE` vs pipe select bits), so callers must gate usage by platform exactly as the C file does.
- Study notes: this file is the best quick reference for understanding how `i9xx_plane_ctl()` maps DRM formats and plane state into register values.
