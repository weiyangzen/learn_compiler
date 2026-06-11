## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi_enc.c`
Purpose: componentized DRM HDMI encoder/connector driver for older Allwinner SoCs; it owns mode validation, EDID/DDC hookup, HPD polling, AVI infoframe writes, optional CEC pin ops, and SoC-specific `sun4i_hdmi_variant` register-field/PLL/pad setup data. Integration: binds clocks, reset, MMIO regmap, TMDS clock, internal HDMI I2C adapter, connector/encoder objects, then programs timings and packet control in `sun4i_hdmi_enable()` using DRM atomic connector HDMI state and display info.
Risks/study notes: HDMI VSI handling and AVI clear are explicitly unimplemented; mode acceptance is capped at 165 MHz and depends on `clk_round_rate()` tolerance; many pad/PLL values are hardware magic, and the variant table is the real portability boundary for DDC/TMDS/PLL behavior.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi_i2c.c`
Purpose: implements the HDMI block’s DDC engine as a Linux `i2c_adapter`, including FIFO chunking, implicit read/write commands, controller reset, and clocked polling through regmap fields. Important symbols are `fifo_transfer()`, `xfer_msg()`, `sun4i_hdmi_i2c_xfer()`, and `sun4i_hdmi_init_regmap_fields()`, which materialize the per-variant register layout into runtime `regmap_field`s.
Dependencies/integration: depends on `sun4i_hdmi_variant` field descriptors and `sun4i_ddc_create()`/`ddc_clk`; used by the encoder file for EDID reads. Risks/study notes: transfer timing is fully poll-based with fixed 100 kHz assumptions, visible variant initializers in the prompt do not populate `field_ddc_int_mask`, and error handling collapses multiple hardware fault causes to `-EIO`.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi_tmds_clk.c`
Purpose: custom clock provider for HDMI TMDS generation, exposing parent selection plus divider/half-clock control through HDMI PLL/PAD registers. Key logic is in `sun4i_tmds_determine_rate()`, `sun4i_tmds_calc_divider()`, `sun4i_tmds_set_rate()`, and `sun4i_tmds_get/set_parent()`.
Dependencies/integration: created during HDMI bind and then used by mode validation, DDC parent clock selection, and enable paths. Risks/study notes: divider search is limited to small integer ranges and prefers rates not above target; register semantics are partly inferred from hardware behavior, so the `div_offset` variant knob is critical to SoC correctness.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_layer.c`
Purpose: DE1 plane/layer implementation, handling atomic plane state lifecycle and deciding whether a plane is serviced directly by the backend or via the frontend conversion/scaling block. Important paths are `sun4i_backend_layer_atomic_update()`/`_disable()`, the custom state copy/reset helpers, and format/modifier exposure via `sun4i_layer_format_mod_supported()`.
Dependencies/integration: talks to `sun4i_backend` and optional `sun4i_frontend`, then exposes planes to the engine/CRTC layer. Risks/study notes: frontend use is tracked only by a boolean in plane state and teardown is deferred via a backend flag; supported formats split between backend-only and frontend-assisted paths, so study both arrays and the frontend format helpers together.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_layer.h`
Purpose: header defining the DE1 plane wrapper `struct sun4i_layer`, extended atomic state `struct sun4i_layer_state`, and cast helpers. Integration role is purely ABI/internal structure sharing between layer, backend, and frontend code.
Risks/study notes: `pipe` exists in state but is not used in the visible implementation; the important extension field here is `uses_frontend`, which explains why custom duplicate/reset/destroy hooks are required.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_lvds.c`
Purpose: small LVDS output wrapper that discovers a panel/bridge on TCON channel 0, creates a DRM encoder/connector, and sequences panel prepare/enable around encoder enable/disable. Key symbols are `sun4i_lvds_init()`, `sun4i_lvds_get_modes()`, and the connector/encoder helper tables.
Dependencies/integration: called from TCON bind when the DT remote node on output port 1 looks like `"panel-lvds"`; it relies on DRM panel or bridge discovery rather than direct timing programming. Risks/study notes: if discovery fails it silently disables LVDS output; connector creation happens only for panel-backed paths, while bridge-only paths attach without a local connector.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_lvds.h`
Purpose: public prototype for `sun4i_lvds_init()`. Integration is minimal: TCON code uses it to attach LVDS outputs.
Study notes: no extra config or structures live here; the real behavior is entirely in `sun4i_lvds.c` plus TCON mode programming.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_rgb.c`
Purpose: RGB/TFT output wrapper similar to LVDS, but with a substantive `mode_valid` implementation that checks sync widths, horizontal/vertical limits, and pixel-clock tolerance against the TCON dot clock. Important symbols are `sun4i_rgb_mode_valid()`, `sun4i_rgb_init()`, and the panel/bridge-backed enable/disable helpers.
Dependencies/integration: used by TCON channel 0 when the attached endpoint is not LVDS; it relies on `tcon->dclk`, `drm_of_find_panel_or_bridge()`, and panel/bridge objects. Risks/study notes: bridge-backed outputs enforce a 0.5% clock tolerance via `clk_round_rate()`, panel-backed outputs skip that check entirely, and the TCON divider bounds are mutated during validation.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_rgb.h`
Purpose: prototype-only header for `sun4i_rgb_init()`. Integration is direct from TCON bind code.
Study notes: no hidden policy here; RGB behavior is split between this init wrapper and TCON channel-0 programming.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tcon.c`
Purpose: core timing-controller driver for multiple Allwinner generations, covering component bind/probe, DT graph to engine matching, clock/reset/regmap/IRQ setup, vblank delivery, mux programming, and per-encoder mode programming for RGB, LVDS, HDMI/TVDAC, and DSI CPU-interface output. Important symbols include `sun4i_tcon_mode_set()`, `sun4i_tcon_set_status()`, `sun4i_tcon_handler()`, `sun4i_tcon_find_engine()`, and the large `sun4i_tcon_quirks`/`of_device_id` tables.
Dependencies/integration: this is the hub between the engine/CRTC side and output drivers (`sun4i_rgb`, `sun4i_lvds`, `sun6i_mipi_dsi`, HDMI/TV encoders) and relies heavily on connector display info for dithering, pixel depth, and bus polarity. Risks/study notes: several paths use undocumented magic constants and timing formulas; DT matching supports both corrected and legacy graph layouts, which is powerful but fragile; LVDS availability is gated by optional reset/clock properties and can be disabled purely by DT omissions.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tcon.h`
Purpose: register/bitfield header plus the public `sun4i_tcon` and `sun4i_tcon_quirks` definitions. It encodes the TCON hardware programming surface: global control/IRQ, channel timing registers, CPU interface, LVDS analog blocks, muxing, and helper prototypes.
Dependencies/integration: included across TCON, DCLK, RGB/LVDS, and DSI code. Study notes: the quirk structure documents the main hardware variation axes (`has_channel_*`, LVDS support, mux callbacks, divider limits); many macros subtract 1 from sizes internally, so callers must pass real pixel counts.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tcon_dclk.c`
Purpose: custom clock for TCON0 pixel output, with enable/gate, divider rate control, and 120-degree phase programming via TCON registers. Key logic is `sun4i_dclk_determine_rate()` bounded by `tcon->dclk_min_div/max_div`, plus `sun4i_dclk_get/set_phase()`.
Dependencies/integration: created during TCON bind for channel-0-capable hardware and then used by RGB/LVDS/DSI mode setup and RGB validation. Risks/study notes: `set_rate` writes `parent_rate / rate` directly, so correctness depends on `determine_rate()` choosing an exact or near-exact divider beforehand; phase support is coarse and register-backed, not abstracted per output type.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tcon_dclk.h`
Purpose: prototype header for DCLK creation/free helpers. Integration is internal to TCON initialization and teardown.
Study notes: no extra policy here; rate/phase semantics are defined in the C file and TCON register header.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_tv.c`
Purpose: analog TV encoder driver exposing a composite connector with NTSC/PAL TV-mode properties, then programming the TVE registers from fixed per-standard tables during atomic enable. Important symbols are `struct tv_mode`, `tv_modes[]`, `sun4i_tv_enable()`, and the connector TV property setup via `drm_mode_create_tv_properties()`.
Dependencies/integration: component-bound encoder on `DRM_MODE_ENCODER_TVDAC`, tied to TCON channel 1 and to engine color-correction hooks. Risks/study notes: only NTSC and PAL are supported; the programming model is table-driven but filled with unexplained constants, and connector detect/hotplug is absent so output selection is policy-driven rather than presence-driven.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun6i_drc.c`
Purpose: minimal component driver that only powers up the Dynamic Range Control block by deasserting reset, enabling clocks, and forcing the module clock to 300 MHz. There is no exposed DRM object or register programming beyond resource bring-up.
Dependencies/integration: likely needed as a side component in display pipelines where the block must be clocked/reset for the system to function. Risks/study notes: this is effectively infrastructure, not feature logic; failure modes are almost entirely clock/reset related.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun6i_mipi_dsi.c`
Purpose: full MIPI DSI host/encoder/connector driver for A31/A64/A100-style hardware, including packet ECC/CRC helpers, instruction-engine programming, video timing/blanking packet construction, D-PHY bring-up, and limited DCS read/write transfer support. Key areas are `sun6i_dsi_encoder_enable()/disable()`, `sun6i_dsi_setup_*()` helpers, `sun6i_dsi_start()`, and the `mipi_dsi_host_ops` transfer path.
Dependencies/integration: integrates with TCON CPU-interface mode, Linux PHY and regulator frameworks, DRM panel discovery, and the MIPI DSI host framework. Risks/study notes: the file documents a known sequencing compromise where panel enable happens before HS entry because DCS commands fail later; transfer support is narrow (notably only 1-byte reads in the visible code), and much of the timing math is hardware-specific and only lightly justified.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun6i_mipi_dsi.h`
Purpose: shared definitions for the DSI driver, including `SUN6I_DSI_TCON_DIV`, per-SoC `sun6i_dsi_variant`, and the runtime `sun6i_dsi` object embedding DRM encoder/connector and `mipi_dsi_host`. Integration is between the implementation file and TCON code.
Study notes: the inline casts define the expected ownership graph; the variant flags only model module-clock presence and whether its rate must be forced.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_csc.c`
Purpose: color-space-conversion programming for sun8i layers, selecting YUV->RGB or YVU->RGB coefficient tables based on framebuffer format, color encoding, and color range. Important symbols are the `yuv2rgb`/`yuv2rgb_de3` coefficient tables, `sun8i_csc_get_mode()`, `sun8i_csc_setup()`, and `sun8i_de3_ccsc_setup()`.
Dependencies/integration: called from layer code through `sun8i_csc_config()` and depends on mixer generation/layout details from `sun8i_mixer.h`. Risks/study notes: coefficients are static tables with different hardware encodings for DE2 vs DE3; YVU formats are handled by swapping coefficient write positions rather than separate tables.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_csc.h`
Purpose: CSC register offsets/macros and prototype for `sun8i_csc_config()`. Integration is between mixer/layer code and CSC programming.
Study notes: `CCSC_*_LAYOUT` offsets are central because the mixer family reuses CSC units with different MMIO placement.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_dw_hdmi.c`
Purpose: wrapper around Synopsys `dw_hdmi` for newer Allwinner SoCs, handling reset/regulator/clock/PHY bring-up, possible-CRTC discovery, TMDS clock rate updates, and SoC-specific mode limits. Important symbols are `sun8i_dw_hdmi_bind()`, `sun8i_dw_hdmi_find_possible_crtcs()`, the `mode_valid_*()` quirk callbacks, and the `sun8i_dw_hdmi_quirks` table.
Dependencies/integration: bridges DRM encoder state into `dw_hdmi_bind()` and uses an external Allwinner HDMI PHY component plus optional TCON TOP graph traversal. Risks/study notes: `drm_simple_encoder_init()` is called without visible error handling, multi-CRTC discovery depends on DT graph correctness, and the H6 path enables `use_drm_infoframe` while older paths rely more on PHY-side quirks.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_dw_hdmi.h`
Purpose: shared register definitions and data structures for the DW-HDMI wrapper and the Allwinner HDMI PHY driver/clock helper. Important structures are `sun8i_hdmi_phy_variant`, `sun8i_hdmi_phy`, `sun8i_dw_hdmi_quirks`, and `sun8i_dw_hdmi`.
Integration/study notes: this header is the ABI boundary between wrapper, PHY, and PHY-clock code; the large register macro set documents that newer HDMI support is split between Synopsys IP and a substantial vendor PHY block.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_hdmi_phy.c`
Purpose: Allwinner HDMI PHY driver covering multiple PHY generations, with two programming styles: custom `dw_hdmi_phy_ops` for A83T/H3-family PHYs and static MPLL/current/phy-config tables for H6. Important paths are `sun8i_hdmi_phy_init_*()`, `sun8i_*_hdmi_phy_config()`, `sun8i_hdmi_phy_init()/deinit()`, and `sun8i_hdmi_phy_set_ops()`.
Dependencies/integration: probe registers the PHY platform device, `sun8i_dw_hdmi` later grabs it by DT phandle and hands its ops/data into `dw_hdmi`. Risks/study notes: this file is dense with BSP-derived magic values and delay-sensitive analog sequencing; H3 init ignores the return of the calibration poll in the visible code, and `sun8i_hdmi_phy_init()` creates the optional PHY clock during init rather than probe, making bring-up order worth tracing carefully.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_hdmi_phy_clk.c`
Purpose: custom clock provider for PHY-internal PLL predivision and parent selection, exposing a logical `hdmi-phy-clk` over `PLL_CFG1/2` fields. Key logic is `sun8i_phy_clk_determine_rate()`, `sun8i_phy_clk_set_rate()`, and parent get/set helpers.
Dependencies/integration: used only on PHY variants with `has_phy_clk`; created from `sun8i_hdmi_phy_init()`. Risks/study notes: rate selection is simple integer predivision up to 16, and it assumes the parent PLL sources are stable/available via the PHY variant’s clock names.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_mixer.c`
Purpose: DE2/DE3/DE33 mixer/engine driver, providing DRM plane format mapping, plane routing/blending commit, mode-size/interlace programming, component bind, DMA constraints, and SoC-specific mixer configuration tables. Important symbols are `de2_formats[]`, `sun8i_mixer_drm_format_to_hw()`, `sun8i_mixer_commit()`, `sun8i_layers_init()`, `sun8i_mixer_init()`, and `sun8i_mixer_cfg`.
Dependencies/integration: this is the display-engine side consumed by TCON/CRTC code and by UI/VI layer implementations; it maintains the engine list used for DT graph matching. Risks/study notes: the block is limited to 32-bit DMA addresses, several SoCs require hardcoded module clock rates, DE33 splits control across `top` and `display` regmaps with channel remapping, and full register-space zeroing is used as reset strategy on DE2/DE3.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun8i_mixer.h`
Purpose: mixer register definitions, format IDs, layer/mixer configuration structs, and cast/base helpers for DE2/DE3/DE33. It documents the hardware model: blender, channels, global control, sub-engine enables, channel mapping, and per-generation register layout differences.
Integration/study notes: `sun8i_layer_cfg` and `sun8i_mixer_cfg` are the main configuration ABI passed into layer init and mixer bind; the helper inlines (`sun8i_blender_base`, `sun8i_blender_regmap`, `sun8i_channel_base`) explain how the same higher-level code spans three hardware families.
