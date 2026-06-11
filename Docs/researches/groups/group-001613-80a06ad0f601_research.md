## `sources/bpf-next/drivers/gpu/drm/ast/ast_post.c`
- Purpose: low-level AST GPU POST helpers for indirect MMIO access, generation-specific POST dispatch, and a memory-controller self-test path.
- Important symbols: `__ast_mindwm()` / `__ast_moutdwm()` program window registers at `0xf004`/`0xf000` then access `0x10000 + low16(addr)`; `ast_post_gpu()` selects `ast_2600_post`/`2500`/`2300`/`2100`/`2000_post()` by `AST_GEN(ast)`; `mmc_test()` and `mmc_test_burst()` drive register `0x1e6e0070` with `TIMEOUT` `5000000`.
- Dependencies: `ast_drv.h` for `struct ast_device`, `AST_GEN()`, register read/write helpers; `ast_post.h` for prototypes; generation-specific POST routines are declared elsewhere.
- Integration role: sits at early bring-up time before normal display operation, especially for VRAM/controller init and simple BMC memory-controller diagnostics.
- Risks: busy-wait loops have no sleep/backoff; failure paths return only booleans/ints with no diagnostic context; hard-coded magic MMIO addresses make hardware assumptions explicit and fragile.
- Study notes: `mmc_test()` treats bit `0x2000` as immediate failure and waits for any `0x3000` completion bit; `ast_post_gpu()` is only a dispatcher, not the actual per-generation init logic.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_post.h`
- Purpose: shared POST/DRAM-training interface and mini data description layer for AST DRAM timing tables.
- Important symbols: `struct ast_dramstruct { u16 index; u32 data; }`; control indices `__AST_DRAMSTRUCT_UDELAY` and `__AST_DRAMSTRUCT_INVALID`; helper macros like `AST_DRAMSTRUCT_INIT()`, `AST_DRAMSTRUCT_UDELAY()`, `AST_DRAMSTRUCT_IS()`.
- Dependencies: forward-declares `struct ast_device`; expects MMIO helpers using `__iomem`; includes only basic kernel types.
- Integration role: common contract between generic POST code and generation-specific DRAM table consumers.
- Risks: header exposes only part of the POST API; generation-specific functions listed here (`ast_2000_set_def_ext_reg`, `ast_2300_set_def_ext_reg`) imply cross-file coupling via shared magic indices.
- Study notes: the DRAM table format mixes actual register writes with pseudo-commands like microsecond delays, so table walkers must branch on `index`.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_reg.h`
- Purpose: register/bitfield catalog for AST VGA/MMIO control and AST DisplayPort-related extended registers.
- Important symbols: IO offsets like `AST_IO_MM_OFFSET`, `AST_IO_VGACRI`; enable/status bits such as `AST_IO_VGAER_VGA_ENABLE`, `AST_IO_VGACRA1_MMIO_ENABLED`, VRAM init status masks, transmitter type encodings in `AST_IO_VGACRD1_TX_TYPE_MASK`, and DP status bits like `AST_IO_VGACRDC_LINK_SUCCESS`.
- Dependencies: only `linux/bits.h`; pure macro header consumed by implementation files.
- Integration role: centralizes hardware ABI constants for AST register programming and status decode.
- Risks: semantics depend entirely on correct chip documentation; several fields are mirrored from other blocks or have special meanings by generation, so misuse is easy.
- Study notes: transmitter type encodings distinguish VBIOS-provided external chips (`SIL164`, `ITE66121`, etc.) from embedded/AST-native DP paths.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_sil164.c`
- Purpose: DRM encoder/connector setup for AST systems using a SIL164-style TMDS/DVI output path.
- Important symbols: `ast_sil164_output_init()` creates DDC, a `DRM_MODE_ENCODER_TMDS` encoder, and a `DRM_MODE_CONNECTOR_DVII` connector; helper callbacks implement EDID probing and mode fallback.
- Dependencies: DRM atomic/probe/EDID helpers, `ast_ddc_create()` from `ast_ddc.h`, AST-private connector wrapper from `ast_drv.h`.
- Integration role: plugs one physical output backend into AST’s DRM device model; DDC detection is used for both hotplug polling and mode enumeration.
- Risks: `detect_ctx()` always returns `connector_status_connected` even though it updates `physical_status` separately; fallback behavior intentionally exposes generic no-EDID modes, which may hide physical disconnects from upper layers.
- Study notes: when no monitor is detected, the code still exposes up to `4096x4096` modes and prefers `1024x768` for BMC compatibility.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_tables.h`
- Purpose: static legacy VBIOS-style mode programming tables ported from xf86-video-ast.
- Important symbols: `vbios_stdtable[]` indexed by `TextModeIndex`/`EGAModeIndex`/`VGAModeIndex`/`HiCModeIndex`/`TrueCModeIndex`; each entry bundles sequencer/CRTC/attribute-like byte arrays.
- Dependencies: `ast_drv.h` for `struct ast_vbios_stdtable`, which is not shown here.
- Integration role: lookup data for older VGA/VBIOS register programming paths rather than modern DRM mode generation.
- Risks: table contents are opaque magic values with no inline structure labels beyond comments; correctness depends on exact consumer interpretation.
- Study notes: this is data-only; understanding requires pairing with the code that copies each sub-array into hardware register blocks.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_vbios.c`
- Purpose: AST mode database and selector that maps DRM display modes onto AST VBIOS timing entries.
- Important symbols: many `static const struct ast_vbios_enhtable` arrays keyed by resolution; `res_table*` groups by capability (`wuxga`, `fullhd`, `wsxga_p`, base); `ast_vbios_find_mode()` picks the best refresh not exceeding requested refresh while filtering sync polarity mismatches.
- Dependencies: `ast_drv.h` for device capability booleans like `support_wuxga`; `ast_vbios.h`; DRM mode refresh helper.
- Integration role: provides hardware-native timing entries for AST chips instead of synthesizing arbitrary timings.
- Risks: only modes present in tables are selectable; refresh choice is “highest <= requested” rather than exact-match-first by all timing attributes; sync-flag filtering is asymmetric and table-dependent.
- Study notes: capability booleans gate which resolution families are searchable before falling back to the basic 4:3 table set.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_vbios.h`
- Purpose: public AST VBIOS mode-table definitions, flags, and clock indices.
- Important symbols: mode flags like `WideScreenMode`, `NHSync`/`PVSync`, `AST2500PreCatchCRT`; clock IDs `VCLK25_175` through `VCLK118_25`; `struct ast_vbios_enhtable`; `AST_VBIOS_INVALID_MODE`; `ast_vbios_mode_is_valid()`.
- Dependencies: basic kernel types; forward declarations for `ast_device` and `drm_display_mode`.
- Integration role: shared schema for the table data in `ast_vbios.c` and whatever consumes selected entries for register programming.
- Risks: `AST_VBIOS_INVALID_MODE` initializes 12 fields for a 13-field struct, relying on trailing zero-fill; clock IDs are hardware-specific enums, not actual frequencies.
- Study notes: the inline validity test only checks `ht`, `vt`, and `refresh_rate`, so sentinel termination depends on zeroed core geometry fields.

## `sources/bpf-next/drivers/gpu/drm/ast/ast_vga.c`
- Purpose: DRM encoder/connector setup for AST’s analog VGA output path.
- Important symbols: `ast_vga_output_init()` mirrors the SIL164 path but uses `DRM_MODE_ENCODER_DAC` and `DRM_MODE_CONNECTOR_VGA`.
- Dependencies: same DRM helper stack as `ast_sil164.c`, plus `ast_ddc_create()` and AST connector wrapper types.
- Integration role: analog output backend for AST cards; shares the same “physical status + no-EDID fallback modes” policy as the DVI path.
- Risks: `detect_ctx()` also always reports connected at the API boundary while tracking real DDC state in `physical_status`; user-visible hotplug semantics depend on higher-level AST handling of `epoch_counter` and `physical_status`.
- Study notes: this file is effectively the VGA specialization of the SIL164 logic with different connector/encoder types.

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/Kconfig`
- Purpose: Kconfig entry for the Atmel HLCDC DRM driver.
- Important symbols/configuration: `CONFIG_DRM_ATMEL_HLCDC` is `tristate`; depends on `DRM`, `OF`, `COMMON_CLK`, and either `MFD_ATMEL_HLCDC && ARM` or `COMPILE_TEST`; selects DRM DMA/KMS/panel helpers.
- Dependencies: expects the Atmel HLCDC MFD parent to provide the underlying controller resources on real ARM targets.
- Integration role: build-time gate for the whole `drivers/gpu/drm/atmel-hlcdc/` subtree.
- Risks: `COMPILE_TEST` permits non-target builds, so runtime assumptions still rely on correct DT/MFD integration.
- Study notes: selecting `DRM_CLIENT_SELECTION` implies the generic client path is used instead of older fbdev-only bring-up.

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/Makefile`
- Purpose: build recipe for the Atmel HLCDC DRM driver.
- Important symbols/configuration: composite object `atmel-hlcdc-dc-y` includes `crtc`, `dc`, `output`, and `plane` objects; exported under `obj-$(CONFIG_DRM_ATMEL_HLCDC)`.
- Dependencies: matches the Kconfig symbol above.
- Integration role: defines the translation-unit split: core device/driver logic, CRTC control, output/bridge attachment, and plane/layer handling.
- Risks: none in logic; useful mainly to understand which source files form the driver binary.
- Study notes: there are no optional sub-objects here, so all HLCDC functionality in this subset is always compiled together when enabled.

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_crtc.c`
- Purpose: CRTC implementation for Atmel HLCDC/XLCDC, including mode programming, enable/disable sequencing, vblank/event handling, and output-format selection.
- Important symbols: custom `struct atmel_hlcdc_crtc_state` adds `output_mode` and `dpi`; `atmel_hlcdc_crtc_mode_set_nofb()` programs timing/clock divider registers; `atmel_hlcdc_crtc_select_output_mode()` intersects or unions connector bus-format capabilities; atomic hooks manage runtime PM and page-flip events.
- Dependencies: regmap/clk/PM/pinctrl APIs, videomode helpers, DRM atomic helpers, and plane-side helpers `atmel_hlcdc_plane_prepare_disc_area()` / `_prepare_ahb_routing()`.
- Integration role: central coordinator between connectors/encoders, planes, and HLCDC hardware timing/output-mode registers.
- Risks: clock-divider heuristic is hardware-specific and silent on approximation error; several PM calls ignore return values beyond initial `get_sync`; output-format resolution depends on connector-provided bus formats and can fail with `-EINVAL` when no common format exists.
- Study notes: XLCDC differs materially from HLCDC in mode bits and DPI handling; the file abstracts that via `dc->desc->is_xlcdc`.

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_dc.c`
- Purpose: top-level DRM driver/device glue for Atmel HLCDC, plus SoC-specific capability tables and IRQ/modeset lifecycle.
- Important symbols: many `static const struct atmel_hlcdc_dc_desc` / `layer_desc` tables keyed by compatible string; `atmel_hlcdc_dc_mode_valid()` validates porch/pulse widths; `atmel_hlcdc_dc_irq_handler()` routes SOF and per-layer IRQs; `atmel_hlcdc_dc_load()` / `_unload()` manage clocks, PM, vblank, modeset init, and IRQs.
- Dependencies: platform driver framework, MFD-provided `struct atmel_hlcdc`, DRM GEM DMA/fbdev helpers, plane/CRTC/output creation helpers from sibling files.
- Integration role: binds DT-compatible hardware variants to one DRM driver with per-SoC register layouts and capabilities.
- Risks: suspend/resume path stores atomic state and IMR but does not show extra error recovery if clock enable fails; `mode_valid()` uses `max_spw` for both H/V sync length checks, which is intentional here but easy to misread; capability tables are large and manual.
- Study notes: this file is the capability matrix for the family; most behavioral variation is driven by `dc->desc` and the `ops` vtable.

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_dc.h`
- Purpose: shared hardware ABI and driver-internal structures for HLCDC/XLCDC.
- Important symbols: large register/bit macro set for layer/common/XLCDC blocks; `struct atmel_hlcdc_layer_cfg_layout`, DMA descriptor layout `struct atmel_hlcdc_dma_channel_dscr`, layer/plane/controller structs, `struct atmel_lcdc_dc_ops`, and `struct atmel_hlcdc_dc_desc`.
- Dependencies: `regmap`, DRM plane/core types, MFD `struct atmel_hlcdc` from the parent subsystem.
- Integration role: contract layer connecting the driver’s per-file logic and describing per-SoC register placement.
- Risks: many layout fields use `0` as “unsupported”, so consumers must guard every access; DMA descriptor order/alignment is hardware-defined and must not drift.
- Study notes: the ops table is the main HLCDC vs XLCDC abstraction point for scaler, buffer programming, IRQ debug, and atomic enable/disable behavior.

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_output.c`
- Purpose: discovers OF graph endpoints, derives bus formats, allocates simple encoders, and attaches downstream bridges.
- Important symbols: `struct atmel_hlcdc_rgb_output` caches `bus_fmt`; `atmel_hlcdc_of_bus_fmt()` maps `bus-width` values 12/16/18/24 to media bus formats; `atmel_hlcdc_create_outputs()` scans endpoints and attaches bridges.
- Dependencies: OF graph APIs, DRM bridge/of/simple KMS helpers, `atmel_hlcdc_dc.h`.
- Integration role: converts DT topology into DRM encoder+bridge chains consumable by the CRTC output-mode selection logic.
- Risks: only `bus-width` is parsed, so richer bus-format distinctions are not represented; endpoint scan heuristic continues through sparse indices and treats `-ENODEV` specially.
- Study notes: the encoder type is `DRM_MODE_ENCODER_NONE`; real signaling is inferred from the attached bridge and stored bus format.

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_plane.c`
- Purpose: plane implementation for HLCDC/XLCDC including format mapping, rotation/scaling math, DMA descriptor management, discard-area optimization, AHB routing, and per-plane atomic update.
- Important symbols: `struct atmel_hlcdc_plane_state`; format tables `atmel_hlcdc_plane_rgb_formats` / `_rgb_and_yuv_formats`; scaler setup variants for HLCDC vs XLCDC; `atmel_hlcdc_plane_atomic_check()` computes offsets/strides for rotation and validates scaling limits; ops tables `atmel_hlcdc_ops` and `atmel_xlcdc_ops`.
- Dependencies: DMA pool, DRM atomic/framebuffer/GEM DMA helpers, hardware abstractions from `atmel_hlcdc_dc.h`.
- Integration role: owns most per-layer programming and bridges generic DRM plane state to hardware DMA/scaler/color-conversion registers.
- Risks: discard-area detection is explicitly simplistic and only picks one largest opaque overlay; scaling with alpha-capable formats is restricted; DMA descriptors are duplicated per plane state, so memory/resource correctness depends on reset/destroy paths staying paired.
- Study notes: rotation math rewrites buffer offsets plus `xstride`/`pstride`; XLCDC scaling uses separate luma/chroma factors and special halving for subsampled YUV.

## `sources/bpf-next/drivers/gpu/drm/bridge/Kconfig`
- Purpose: top-level Kconfig menu for DRM bridge drivers and common bridge framework options.
- Important symbols/configuration: core symbols `DRM_BRIDGE`, `DRM_PANEL_BRIDGE`, `DRM_AUX_BRIDGE`, `DRM_AUX_HPD_BRIDGE`; many per-chip `config DRM_*` entries; submenu sources additional bridge subdirectories.
- Dependencies: typically `OF`, I2C/SPI/CLK/REGMAP, and DRM helper subsystems as selected per bridge.
- Integration role: central build-time registry for bridge-family support across the DRM subsystem.
- Risks: dependency/`select` graph is large; some options default on indirectly, so build inclusion can be broader than expected.
- Study notes: `DRM_MICROCHIP_LVDS_SERIALIZER` explicitly depends on `DRM_ATMEL_HLCDC`, showing one concrete cross-subsystem bridge/controller linkage.

## `sources/bpf-next/drivers/gpu/drm/bridge/Makefile`
- Purpose: build map for generic bridge drivers and subdirectories.
- Important symbols/configuration: one-line `obj-$(CONFIG_...)` mappings for each bridge; `tda998x-y` composite; subdirectory inclusion for `analogix/`, `cadence/`, `imx/`, and `synopsys/`.
- Dependencies: Kconfig symbols from the bridge menu.
- Integration role: ties the bridge menu to actual object composition and reveals which drivers are single TU versus multi-file.
- Risks: none in runtime logic; useful for understanding compilation boundaries.
- Study notes: `adv7511/` is built as a subdirectory object when `CONFIG_DRM_I2C_ADV7511` is enabled.

## `sources/bpf-next/drivers/gpu/drm/bridge/adv7511/Kconfig`
- Purpose: Kconfig for Analog Devices ADV7511-family bridge, optional audio, and optional CEC support.
- Important symbols/configuration: `CONFIG_DRM_I2C_ADV7511` selects DRM HDMI/bridge helpers and MIPI DSI; `CONFIG_DRM_I2C_ADV7511_AUDIO` depends on `SND_SOC`; `CONFIG_DRM_I2C_ADV7511_CEC` defaults `y`.
- Dependencies: `OF`, `REGMAP_I2C`, DRM helper stacks, and optionally sound/CEC helper infrastructure.
- Integration role: controls which companion source files are built into the ADV7511 driver object.
- Risks: audio and CEC compile-time stubs materially change bridge ops surface; DSI selection is unconditional under the main symbol because ADV7533/7535 live in the same driver family.
- Study notes: audio and CEC are split out but wired back into the main bridge through conditional function pointers.

## `sources/bpf-next/drivers/gpu/drm/bridge/adv7511/Makefile`
- Purpose: build recipe for the ADV7511 family driver.
- Important symbols/configuration: base object `adv7511-y := adv7511_drv.o adv7533.o`; optional additions `adv7511_audio.o` and `adv7511_cec.o` keyed by config symbols.
- Dependencies: the Kconfig entries above.
- Integration role: shows that ADV7533/7535 DSI support is always part of the base driver, while audio/CEC are optional feature slices.
- Risks: none in runtime logic.
- Study notes: the final loadable object is `adv7511.o`.

## `sources/bpf-next/drivers/gpu/drm/bridge/adv7511/adv7511.h`
- Purpose: register map, data structures, enums, and cross-file prototypes for the ADV7511/ADV7533/ADV7535 HDMI bridge driver.
- Important symbols: large register/bit macro catalog; `struct adv7511_link_config`, `struct adv7511_video_config`, `struct adv7511_chip_info`, and main `struct adv7511`; compile-time stub prototypes for optional audio/CEC support.
- Dependencies: I2C/regmap/regulator/HDMI/DRM bridge+connector+DSI core APIs.
- Integration role: single shared ABI between the main driver and its audio/CEC/DSI companion files.
- Risks: heavy reliance on raw register constants; state struct mixes generic HDMI, DSI, CEC, EDID, and power management fields, so lifecycle coordination is nontrivial.
- Study notes: `reg_cec_offset` in `chip_info` is the key family quirk letting ADV7533 reuse the CEC logic on a shifted register window.

## `sources/bpf-next/drivers/gpu/drm/bridge/adv7511/adv7511_audio.c`
- Purpose: HDMI audio programming for the ADV7511 bridge via the DRM bridge HDMI-audio hooks.
- Important symbols: `adv7511_calc_cts_n()` and `adv7511_update_cts_n()` compute/program HDMI audio clock recovery; `adv7511_hdmi_audio_prepare()` maps ALSA/HDMI codec formats to ADV7511 register fields; startup/shutdown enable or clear packet generation and infoframes.
- Dependencies: ALSA HDMI codec APIs, DRM HDMI state helper, regmap access via `struct adv7511`.
- Integration role: optional feature module backing `.hdmi_audio_*` bridge ops from `adv7511_drv.c`.
- Risks: sample-rate switch has no default initialization for unsupported rates beyond immediate `-EINVAL`; SPDIF/I2S differences are encoded via several independent register writes and state fields.
- Study notes: the driver updates the connector’s HDMI audio infoframe through DRM helpers rather than assembling packets entirely by hand.

## `sources/bpf-next/drivers/gpu/drm/bridge/adv7511/adv7511_cec.c`
- Purpose: CEC adapter support for ADV7511-family devices, including TX result decoding, RX buffer draining, address programming, and bridge CEC hooks.
- Important symbols: `adv7511_cec_irq_process()` interprets CEC-related `irq1` bits and reads RX buffers in hardware-defined timestamp order; `adv7511_cec_enable()`, `adv7511_cec_log_addr()`, `adv7511_cec_transmit()`, and `adv7511_cec_init()` implement the bridge-facing control path.
- Dependencies: media CEC core, DRM HDMI CEC helper callbacks, regmap/I2C subdevice access, optional clock named `"cec"`.
- Integration role: optional extension behind `.hdmi_cec_*` bridge ops; shares the main interrupt path with HPD/DDC handling.
- Risks: several regmap read failures are silently ignored after best-effort handling; CEC initialization degrades non-fatally to “disabled” for most DT/clock errors except probe defer.
- Study notes: RX ordering logic is important: the hardware exposes “oldest/second/third” metadata separately from physical buffer indices.

## `sources/bpf-next/drivers/gpu/drm/bridge/adv7511/adv7511_drv.c`
- Purpose: main ADV7511-family DRM bridge driver covering probe/remove, regmap setup, power sequencing, IRQ/HPD/DDC handling, EDID fetch, mode/config programming, HDMI infoframe plumbing, and bridge registration.
- Important symbols: `adv7511_power_on/off()`, `adv7511_irq_process()`, `adv7511_get_edid_block()`, `adv7511_mode_set()`, `adv7511_set_link_config()`, and `adv7511_bridge_funcs`; chip variant tables `adv7511_chip_info`, `adv7533_chip_info`, `adv7535_chip_info`.
- Dependencies: I2C ancillary devices for EDID/packet/CEC spaces, regulators/GPIO, DRM bridge+EDID+HDMI helpers, optional MIPI DSI/audio/CEC support.
- Integration role: family hub that binds variant quirks and optional modules into one DRM bridge implementation.
- Risks: unplug resets the chip, so the driver relies on regcache dirty/sync and HPD heuristics to rebuild state; EDID reads temporarily power the chip even when the output is nominally off; multiple ancillary I2C devices mean probe/remove ordering matters.
- Study notes: `bridge.ops` is assembled dynamically based on compiled features and IRQ availability; ADV7533/7535 are treated as DSI-fed members of the same family.

## `sources/bpf-next/drivers/gpu/drm/bridge/adv7511/adv7533.c`
- Purpose: ADV7533/ADV7535-specific DSI-side support layered onto the common ADV7511 bridge core.
- Important symbols: fixed register patches, `adv7533_dsi_config_timing_gen()`, `adv7533_dsi_power_on/off()`, `adv7533_mode_valid()`, `adv7533_attach_dsi()`, `adv7533_parse_dt()`.
- Dependencies: MIPI DSI host/device APIs, OF graph for remote host lookup, common `struct adv7511`.
- Integration role: supplies the family-specific pieces when `chip_info->has_dsi` is set, including DSI device creation and optional internal timing-generator programming.
- Risks: only RGB888 DSI format is configured here; lane count must be 2..4 from DT; mode validity is a simple lane-frequency budget check and does not validate other timing-generator constraints.
- Study notes: CEC register space is reused as a sideband programming window for several ADV7533 timing-generator and HDMI-control registers.

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/Kconfig`
- Purpose: Kconfig menu for Analogix bridge drivers and the shared `DRM_ANALOGIX_DP` core.
- Important symbols/configuration: entries for `DRM_ANALOGIX_ANX6345`, `ANX78XX`, `ANX7625`, and shared `DRM_ANALOGIX_DP`.
- Dependencies: mostly `OF`, DRM, DP helper stacks, and sometimes Type-C/USB-role-switch or regmap/I2C.
- Integration role: build-time control for Analogix bridge support, including the ANX6345 file in this subset.
- Risks: none in logic; relevant mainly for dependency surface.
- Study notes: `DRM_ANALOGIX_DP` is a hidden shared core symbol selected by several concrete bridges.

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/Makefile`
- Purpose: build map for Analogix bridge drivers and the shared DP core.
- Important symbols/configuration: `analogix_dp-objs := analogix_dp_core.o analogix_dp_reg.o analogix-i2c-dptx.o`; per-driver objects for `analogix-anx6345.o`, `anx7625.o`, `analogix-anx78xx.o`.
- Dependencies: Analogix Kconfig symbols.
- Integration role: shows that ANX6345 is standalone while several other drivers share `analogix_dp.o`.
- Risks: none in runtime behavior.
- Study notes: ANX6345 does not use `analogix_dp.o`; it instead includes `analogix-i2c-dptx.h`/`txcommon` helpers directly.

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-anx6345.c`
- Purpose: DRM bridge driver for the Analogix ANX6345 eDP transmitter, handling power rails/reset, AUX channel, DPCD/EDID access, link training, and optional panel integration.
- Important symbols: `struct anx6345`; dual-regmap model over two I2C slave addresses; `anx6345_aux_transfer()`, `anx6345_dp_link_training()`, `anx6345_tx_initialization()`, `anx6345_start()`, connector `get_modes()`, and bridge enable/disable/attach hooks.
- Dependencies: regulators, reset GPIO, dummy I2C devices/regmaps, DRM DP AUX/EDID/panel/bridge APIs, and Analogix I2C helper headers.
- Integration role: presents the chip as a bridge with its own connector and DP AUX-backed EDID path, optionally forwarding to a panel.
- Risks: power sequencing has error paths that can leave one regulator enabled if the second enable fails; mode validation is coarse (`clock <= 154000`, no interlace); start/link-training failures power the device back down immediately.
- Study notes: the driver caches EDID under `lock` and powers the chip on only transiently for EDID if needed; it currently hardcodes 6 bpc input/output assumptions.
