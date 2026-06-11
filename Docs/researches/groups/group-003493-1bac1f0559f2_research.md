## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi4_core.c`
- Purpose: OMAP4/TI81xx HDMI core implementation for EDID/DDC, video core programming, AVI/audio infoframes, audio clocking, and core resource init.
- Important symbols: `hdmi4_read_edid()`, `hdmi4_configure()`, `hdmi4_audio_config()`, `hdmi4_audio_start()/stop()`, and internal helpers like `hdmi_core_ddc_init()`, `hdmi_core_video_config()`, `hdmi_core_audio_config()`.
- Dependencies: heavy use of register helpers/macros from `hdmi.h`/`dss.h` (`REG_FLD_MOD`, `REG_GET`, `hdmi_read_reg`, `hdmi_wait_for_bit_change`), WP-side setup via `hdmi_wp_*`, feature gating via `dss_has_feature()`, and ALSA IEC/CEA structs.
- Integration role: sits between the higher-level OMAP HDMI driver and the raw HDMI core registers; WP config sets transport/timing while this file programs core AV/system/DDC state.
- Risks: EDID path only reads base block plus at most one extension; checksum uses `char` accumulator; audio config mutates caller-owned `audio->cea->db1_ct_cc`; channel mapping is hardcoded; many register sequences assume polling succeeds and return generic `-EIO`/`-ETIMEDOUT`.
- Study notes: note the separation of wrapper vs core responsibilities, the 24-bit-only video packet mode path, and OMAP4-specific audio handling differences such as `CTS` SW/HW mode selection and MCLK feature checks.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi4_core.h`
- Purpose: register map and public API for the OMAP4 HDMI core block.
- Important symbols: system/DDC/AV register offsets, field-value enums (`hdmi_core_inputbus_width`, `hdmi_core_dither_trunc`, `hdmi_core_packet_mode`, audio I2S flags), and config structs `hdmi_core_video_config` and `hdmi_core_packet_enable_repeat`.
- Dependencies: includes `hdmi.h`, so it relies on shared HDMI core/wrapper types such as `struct hdmi_core_data`, `struct hdmi_wp_data`, `struct hdmi_config`, `struct omap_dss_audio`.
- Integration role: ABI between `hdmi4_core.c` and the rest of the DSS HDMI stack; also centralizes register constants used by debug dump code.
- Risks: constants are raw offsets/bit encodings with no compile-time validation; typo-like names such as `HDMI_DEEPCOLORPACKECT*` and `op_dither_truc` can propagate confusion.
- Study notes: compare with `hdmi5_core.h` to see the IP generation shift from simpler OMAP4 AV/system blocks to a larger Synopsys-style HDMI core register layout.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi5.c`
- Purpose: top-level OMAP5/DRA7 HDMI platform driver, handling power/runtime PM, IRQs, output registration, EDID, display enable/disable, and audio-device integration.
- Important symbols: singleton `static struct omap_hdmi hdmi`, power helpers `hdmi_power_on_core()/full()`, IRQ handler `hdmi_irq_handler()`, HDMI ops table `hdmi_ops`, audio callbacks `hdmi_audio_*`, and component bind/unbind flow.
- Dependencies: Linux PM/runtime, regulator, OF graph, component framework, DSS manager APIs, PLL/PHY/WP/core submodules, and `omap-hdmi-audio` child platform device.
- Integration role: orchestrator for HDMI5 sub-blocks. It sequences regulator -> runtime PM -> PLL -> PHY -> core -> manager, and bridges DSS display ops plus audio ops to hardware submodules.
- Risks: global singleton means no multi-instance support; several paths use shared state split between mutex and spinlock; `read_edid()` uses `BUG_ON(r)` after runtime get; audio restore on re-enable mutates/uses saved shallow-copied config.
- Study notes: the IRQ path explicitly works around bogus simultaneous connect/disconnect interrupts by forcing RXDET; EDID reads temporarily force wrapper `SYSCONFIG` into no-idle mode.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi5_core.c`
- Purpose: OMAP5 HDMI core implementation for DDC/I2C EDID access, frame-composer/video-path programming, CSC/range setup, AVI/audio infoframes, and audio packet/core configuration.
- Important symbols: `hdmi5_read_edid()`, `hdmi5_configure()`, `hdmi5_audio_config()`, `hdmi_core_ddc_init()/edid()/uninit()`, `hdmi_core_write_avi_infoframe()`, `hdmi5_core_audio_config()`.
- Dependencies: `drm_edid.h` for `EDID_LENGTH`, ALSA IEC/CEA definitions, shared HDMI helpers/macros, and WP-side format/DMA programming.
- Integration role: programs the larger HDMI5 core after PLL/PHY/WP are prepared by `hdmi5.c`; owns frame composer, packetizer, CSC, sampler, and audio frame composer state.
- Risks: EDID read returns `len` on success even if only base block or truncated extensions were read; polling-based I2C with fixed retry/sleep budget; only limited range and 24-bit color are supported; audio path rejects non-16-bit samples.
- Study notes: AVI programming unpacks the packed infoframe and writes decomposed FC fields, unlike HDMI4 which writes raw bytes into packet RAM; audio layout handling distinguishes only 2/6/8-channel modes.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi5_core.h`
- Purpose: register definitions and public declarations for the OMAP5 HDMI core IP.
- Important symbols: large block maps for interrupts, sampler, packetizer, frame composer, audio, CSC, I2C master; `struct hdmi_core_vid_config`; `struct csc_table`; exported APIs for configure/EDID/audio/init/dump.
- Dependencies: includes `hdmi.h` for shared HDMI/DSS types.
- Integration role: hardware description layer for `hdmi5_core.c` and any diagnostic code that dumps register state.
- Risks: raw offsets cover many subsystems with no namespace isolation beyond prefixes; packet mode enum exists but current implementation hardcodes 24-bit use.
- Study notes: the frame composer and audio register naming reveals this IP is materially different from HDMI4; many configuration routines in `hdmi5_core.c` are simple direct encodings of these offsets.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi_common.c`
- Purpose: shared HDMI helpers for DT lane parsing and ACR (`N`/`CTS`) computation.
- Important symbols: `hdmi_parse_lanes_of()` and `hdmi_compute_acr()`.
- Dependencies: OF property APIs, `hdmi_phy_parse_lanes()`, and shared HDMI types.
- Integration role: reusable glue for both HDMI4/5 driver generations; lane parsing feeds PHY setup, and ACR calculation feeds both audio config paths.
- Risks: `deep_color` is hardcoded to `100`, so the “deep color correction” path is effectively dead in this subset; `CTS` arithmetic uses integer math and assumes supported sample rates only.
- Study notes: ACR code is spec-driven and keyed entirely by sample frequency and pixel clock; callers must supply valid IEC-60958-derived sample rates.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi_phy.c`
- Purpose: HDMI TX PHY lane parsing, lane-to-pad/polarity programming, feature selection by SoC generation, and PHY initialization/configuration.
- Important symbols: `hdmi_phy_parse_lanes()`, `hdmi_phy_configure()`, `hdmi_phy_init()`, feature table `hdmi_phy_features`, and lane permutation table `pad_cfg_list`.
- Dependencies: `omapdss_get_version()`, register helpers from HDMI/DSS headers, platform resource mapping.
- Integration role: sits below HDMI4/5 top-level drivers; converts OF/default lane wiring into PHY register programming and clock mode selection.
- Risks: global `phy_feat` means features are process-global, not per-device; lane parsing assumes exact paired lane encoding; unexpected permutations fall back to index 0 after `WARN_ON`.
- Study notes: `freqout` selection depends on whether TMDS uses LF or HF bit clock and SoC max PHY rate; OMAP5+ additionally toggles BIST control bit 11 before LDO-on sequencing.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi_pll.c`
- Purpose: HDMI-specific PLL front-end: clock computation, DSS PLL registration, power callbacks, and resource initialization for the HDMI PLL block.
- Important symbols: `hdmi_pll_compute()`, `hdmi_pll_init()/uninit()`, local enable/disable callbacks, and hardware capability tables `dss_omap4_hdmi_pll_hw` / `dss_omap5_hdmi_pll_hw`.
- Dependencies: generic DSS PLL framework from `pll.c`, DSS control helpers, WP power control, and `sys_clk`.
- Integration role: converts requested TMDS clock into `dss_pll_clock_info`, then exposes the HDMI PLL as a generic `struct dss_pll` instance used by `hdmi5.c`.
- Risks: naming is slightly inconsistent (`dsi_pll_ops`, `dsi_init_pll_data` in HDMI code); computation uses integer/fractional approximation and assumes one output divider `m2`; no explicit bounds check beyond underlying HW tables.
- Study notes: OMAP5 path supports fractional `mf` and different `clkdco` limits; `sd` sigma-delta setting is derived from `fint * m / 250MHz`.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/hdmi_wp.c`
- Purpose: HDMI wrapper (WP) accessors for IRQ control, PLL/PHY power state, video timing/format registers, audio DMA/audio enable, and resource mapping.
- Important symbols: `hdmi_wp_set_phy_pwr()`, `hdmi_wp_set_pll_pwr()`, `hdmi_wp_video_config_*()`, `hdmi_wp_audio_config_*()`, `hdmi_wp_init()`, `hdmi_wp_get_audio_dma_addr()`.
- Dependencies: shared HDMI/DSS helpers, `omapdss_get_version()` for OMAP4-only audio bits, platform resources.
- Integration role: middle layer between the top-level HDMI drivers and core/PHY/PLL blocks; core files program HDMI internals while this file programs the wrapper transport interface.
- Risks: video stop waits up to ~1s for `FRAME_DONE` and only logs if absent; some power-state helpers rely on `hdmi_wait_for_bit_change()` equality semantics; audio format fields differ by SoC generation.
- Study notes: wrapper timing setup uses raw porch/pulse widths from `hdmi_config`; `hdmi_wp_init_vid_fmt_timings()` halves `y_res` for interlace before programming wrapper size.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/manager-sysfs.c`
- Purpose: sysfs exposure for overlay manager properties such as attached display, default color, transparency keying, alpha blending, and CPR coefficients.
- Important symbols: per-attribute show/store handlers, `manager_sysfs_attrs`, `manager_attr_show()/store()`, `dss_manager_kobj_init()/uninit()`.
- Dependencies: manager callbacks (`get_device`, `get_manager_info`, `set_manager_info`, `apply`), DSS feature flags, and generic kobject/sysfs support.
- Integration role: user/kernel configuration surface for DSS managers; writes update manager state and immediately apply DISPC config.
- Risks: most stores perform read-modify-write plus `apply()` with no explicit locking here; `manager_display_store()` disconnects old device before connecting new one, so failures can leave no display attached.
- Study notes: `trans_key_type` is string-mapped, `cpr_coef` validates signed 10-bit coefficient range, and alpha blending sysfs exists only when `FEAT_ALPHA_FIXED_ZORDER` is present.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/manager.c`
- Purpose: allocation/registration-time initialization and validation helpers for DSS overlay managers.
- Important symbols: global `managers`, `dss_init_overlay_managers()`, `omap_dss_get_overlay_manager()`, `dss_mgr_simple_check()`, `dss_mgr_check()`, and helper checks for z-order, timings, LCD config.
- Dependencies: DSS feature query functions, overlay validation via `dss_ovl_check()`, DISPC timing checks.
- Integration role: provides the manager objects referenced throughout output/overlay drivers and centralizes basic legality checks before manager apply.
- Risks: manager identity assignment is positional via `switch(i)` and assumes a bounded number/order of managers; sysfs init logs errors but does not fail setup.
- Study notes: `dss_mgr_check()` is a composite validator across manager, LCD port, and attached overlay state; free-z-order platforms enforce unique `zorder` across all manager overlays.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/omapdss-boot-init.c`
- Purpose: early boot DT compatibility rewriting for panel/encoder nodes reachable from DSS graph, prefixing `compatible` strings with `omapdss,`.
- Important symbols: `omapdss_boot_init()` (`subsys_initcall`), graph walk `omapdss_walk_device()`, compat rewrite helpers `omapdss_omapify_node()` and `omapdss_update_prop()`.
- Dependencies: OF graph APIs, property update APIs, init-only allocation helpers, global linked-list traversal.
- Integration role: compatibility shim so omapdss-specific panel/encoder drivers can bind to generic-looking DT nodes without changing DT data format permanently.
- Risks: mutates live OF properties at boot; only rewrites non-root graph-reachable nodes; compatibility detection only checks first string for existing prefix.
- Study notes: the traversal tracks visited nodes to avoid cycles and preserves root DSS/output nodes while rewriting downstream endpoints.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/output.c`
- Purpose: generic output registry and output-to-display / manager-ops glue layer.
- Important symbols: `omapdss_output_set_device()/unset_device()`, output registry functions, `omap_dss_find_output*()`, `omapdss_find_mgr_from_display()`, and manager-op dispatchers like `dss_mgr_connect()`.
- Dependencies: global output list protected by `output_lock`, device ref helpers like `omap_dss_get_device()/put_device()`, and externally installed `dss_mgr_ops`.
- Integration role: shared plumbing used by HDMI/SDI/VENC outputs to attach downstream devices and by callers to locate outputs/managers from DT or display objects.
- Risks: manager ops are a single global pointer with no lifetime protection beyond install/uninstall convention; output list iteration is mostly unlocked on read paths.
- Study notes: `omapdss_find_output_from_display()` walks `src` links back to the root output object, which is the key abstraction connecting panels/encoders to DSS outputs.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/overlay-sysfs.c`
- Purpose: sysfs interface for per-overlay assignment and geometry/state controls.
- Important symbols: handlers for `manager`, `position`, `output_size`, `enabled`, `global_alpha`, `pre_mult_alpha`, `zorder`; `overlay_sysfs_attrs`; `dss_overlay_kobj_init()/uninit()`.
- Dependencies: overlay methods (`get_overlay_info`, `set_overlay_info`, `enable/disable`, `set_manager/unset_manager`), manager `apply()`, DISPC runtime PM.
- Integration role: user-facing configuration surface for overlay routing and visible rectangle state.
- Risks: input parsing for `position`/`output_size` uses `simple_strtoul` and minimal delimiter validation; manager reattachment mutates hardware state mid-operation and depends on successful `apply()` after detach/attach.
- Study notes: capability-gated attributes (`global_alpha`, `pre_mult_alpha`, `zorder`) return `-ENODEV` when unsupported instead of silently ignoring.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/overlay.c`
- Purpose: overlay object initialization/teardown plus overlay validity helpers.
- Important symbols: global `overlays`, `dss_init_overlays()`, `omap_dss_get_overlay()`, `dss_ovl_simple_check()`, `dss_ovl_check()`, `dss_ovl_use_replication()`.
- Dependencies: DSS feature queries, sysfs helper `dss_overlay_kobj_init()`, manager timing data.
- Integration role: provides the overlay inventory used by framebuffer and manager code; validation helpers are reused before hardware apply.
- Risks: overlay identity/name setup is positional like managers; simple checks rely on caller-provided `omap_overlay_info` consistency and only partially validate scaling/placement.
- Study notes: `dss_ovl_check()` uses manager resolution to ensure the positioned output rectangle fits the display area; replication decision is tied to RGB12U/RGB16 plus port width > 16.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/pll.c`
- Purpose: generic DSS PLL framework: registry, enable/disable lifecycle, configuration commit helpers, and search utilities for divider calculation.
- Important symbols: `dss_pll_register()/unregister()/find()`, `dss_pll_enable()/disable()/set_config()`, `dss_pll_calc()`, `dss_pll_hsdiv_calc()`, `dss_pll_write_config_type_a()/type_b()`, `dss_pll_wait_reset_done()`.
- Dependencies: Linux clocks, optional regulators, sleep/jiffies timing, low-level register access.
- Integration role: common backend for HDMI PLL and video PLL implementations; SoC-specific front-ends provide `struct dss_pll_hw` and power callbacks, this file handles standard programming flows.
- Risks: global registry is fixed-size (`dss_plls[4]`); several waits are polling loops with hardcoded budgets; config writers assume caller-supplied `cinfo` fits HW tables.
- Study notes: type A and type B writers target different PLL register layouts; type B includes fractional `mf` and `sd` programming, which HDMI OMAP5 uses.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/sdi.c`
- Purpose: SDI output driver for OMAP3-style DSS, covering clock calculation, regulator/power sequencing, manager hookup, and optional OF port-based init.
- Important symbols: singleton `sdi`, `sdi_calc_clock_div()`, `sdi_display_enable()/disable()`, `sdi_connect()/disconnect()`, `sdi_init_port()/uninit_port()`.
- Dependencies: DSS clock/divider helpers, SDI-specific low-level functions (`dss_sdi_init/enable/disable`), regulator API, component framework, OF graph.
- Integration role: another DSS output implementation parallel to HDMI/VENC; it exposes `omapdss_sdi_ops` and drives the LCD manager in SDI mode.
- Risks: global singleton and dual init paths (`component` bind vs `init_port`) can be subtle; clock search widens acceptable pixel clock error heuristically; exact reasons for early clock-div write are explicitly unknown in comments.
- Study notes: SDI forces rising-edge data/sync clocking and bypass IO pad mode; `datapairs` can come from runtime ops or OF endpoint property.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/venc.c`
- Purpose: analog TV encoder (VENC) driver for PAL/NTSC composite or S-video output, including power/runtime PM, DT parsing, WSS handling, and output registration.
- Important symbols: large VENC register list, static `venc_config_pal_trm` / `venc_config_ntsc_trm`, `venc_power_on()/off()`, `venc_set_wss()/get_wss()`, `venc_probe_of()`, component bind/unbind.
- Dependencies: runtime PM, regulator, optional `tv_dac_clk`, DSS manager APIs, OF graph, debugfs dump support.
- Integration role: programs VENC timing/register templates and exposes `omapdss_atv_ops` to higher layers for legacy TV-out.
- Risks: only exact PAL/NTSC timing structs are accepted (`memcmp`-based); DT parse error path returns `0` after logging in `venc_probe_of()`; global singleton again prevents multi-instance handling.
- Study notes: output mode selection depends on DT `ti,channels` and optional polarity inversion; WSS data is inverted because `VENC_L21_WC_CTL:INV=1`.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/video-pll.c`
- Purpose: DRA7 video PLL front-end wrapping generic DSS PLL code with SCP clock/power sequencing and resource lookup for `pll1`/`pll2`.
- Important symbols: `struct dss_video_pll`, `dss_video_pll_init()/uninit()`, `dss_video_pll_enable()/disable()`, helper power/SCP-clock functions, and `dss_dra7_video_pll_hw`.
- Dependencies: generic `pll.c` framework, DSS runtime and control helpers, platform resources, per-PLL input clocks, optional regulator.
- Integration role: exposes non-HDMI video PLLs as `struct dss_pll` instances for other DSS display paths.
- Risks: hardcoded resource/clock name arrays indexed by `id`; DRA7 power-on waits with fixed `msleep(1)` because status is unreliable; no explicit guard against invalid `id` in this subset.
- Study notes: unlike HDMI PLL, this uses generic type-A PLL config writer and SoC clock-control registers external to the PLL register block.

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/omapfb-ioctl.c`
- Purpose: legacy `omapfb` ioctl implementation spanning plane setup/query, memory allocation/query, update mode, color keying, VSYNC/GO waits, TE, memory readback, and display info.
- Important symbols: `omapfb_ioctl()`, `omapfb_setup_plane()`, `omapfb_setup_mem()`, `omapfb_set/get_update_mode()`, `_omapfb_set_color_key()`, `omapfb_memory_read()`.
- Dependencies: framebuffer core, user-copy APIs, DSS overlay/manager/display ops, omapfb internal region locking/allocation helpers, VRFB/OMAPFB UAPI headers.
- Integration role: user-space control plane for old OMAP framebuffer clients, bridging ioctls into overlay manager/display operations.
- Risks: some paths rely on legacy parsing/helpers (`simple_strtoul`, shallow struct copies, static global `omapfb_color_keys[2]`); plane setup temporarily swaps framebuffer region and must unwind carefully on failure; many ioctls assume a display driver callback exists.
- Study notes: memory management distinguishes primary region vs alternate region through encoded `mem_idx`; `FBIO_WAITFORVSYNC` is accepted only for `crt == 0` and then mapped to manager `wait_for_vsync()`.
