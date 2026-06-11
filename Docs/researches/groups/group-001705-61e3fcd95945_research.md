## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_gamma.c`
- Purpose: DRM DDP gamma block driver that programs hardware LUTs, output size, optional dithering, and start/stop/clock control for MediaTek display pipelines.
- Important symbols/config: `struct mtk_disp_gamma_data` captures SoC quirks (`has_dither`, `lut_diff`, `lut_bank_size`, `lut_size`, `lut_bits`); register layout differs for 10-bit (`DISP_GAMMA_LUT_*`) vs 12-bit (`DISP_GAMMA_LUT_12BIT_*` plus `LUT1`); DT match selects `mt8173`, `mt8183`, or `mt8195` data.
- Dependencies/integration: uses DRM gamma state (`state->gamma_lut`, `drm_color_lut_extract`), CMDQ/MMIO helpers (`mtk_ddp_write`), and optional common dither programming via `mtk_dither_set_common`; exported helpers are meant to be called by CRTC/DDP orchestration code.
- Risks: LUT programming assumes the blob matches hardware `lut_size`; `lut_diff` mode stores deltas between adjacent entries and relies on hardware interpreting descending LUTs correctly; descending detection call passes `lut_size - 1`, which makes the helper compare entry 0 with index `lut_size - 2`, a suspicious off-by-one.
- Study notes: the main logic is `mtk_gamma_set()`: bank switching, 10/12-bit packing, optional differential encoding, LUT type flagging, LUT enable, and relay disable.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_merge.c`
- Purpose: driver for the display merge block that can either buffer a single input or merge left/right inputs into one output stream.
- Important symbols/config: `mtk_merge_advance_config()` selects among `CFG_10_10_1PI_2PO_BUF_MODE`, `CFG_10_10_2PI_2PO_BUF_MODE`, and `CFG_11_10_1PI_2PO_MERGE`; DT booleans `mediatek,merge-fifo-en` and `mediatek,merge-mute` enable FIFO tuning and mute register handling.
- Dependencies/integration: used by the DDP path and especially by the OVL adaptor; relies on CMDQ writes, optional async clock/reset, and exposes `mode_valid` to gate modes based on clock and estimated prefetch bandwidth.
- Risks: `mode_valid()` divides by `mode->vtotal - mode->vsync_end` and assumes valid timings with nonzero VBP; `vrefresh`/`bpc` arguments are unused; async reset is only done on non-CMDQ stop paths.
- Study notes: the FIFO thresholds are hard-coded heuristic values for a 594 MHz MMSYS clock, so this file mixes strict register programming with policy about acceptable bandwidth.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_ovl.c`
- Purpose: overlay/compositor driver for OVL blocks, handling layer formats, blending, rotation/reflection, AFBC, vblank IRQs, and per-layer enable/disable.
- Important symbols/config: `struct mtk_disp_ovl_data` describes per-SoC register offsets/capabilities (`layer_nr`, `gmc_bits`, `supports_afbc`, `supports_clrfmt_ext`, `blend_modes`); format conversion is centralized in `mtk_ovl_fmt_convert()`; 10-bit RGB uses the normal color format plus `DISP_REG_OVL_CLRFMT_EXT`.
- Dependencies/integration: consumes `struct mtk_plane_state`/`mtk_plane_pending_state`, DRM format metadata, CMDQ helpers, and exposes capability queries (`get_formats`, `get_blend_modes`, `layer_nr`) for plane/CRTC setup.
- Risks: public layer helpers do not visibly bounds-check `idx` against `layer_nr`; AFBC programming assumes pending header address/pitch fields are already prepared; YUV rotation is explicitly rejected; IRQ handler clears status even if no callback is registered and then returns `IRQ_NONE`.
- Study notes: blending behavior is subtle: on newer SoCs premultiplied vs coverage mode affects hardware color-format selection, while `OVL_CONST_BLEND` is used to ignore missing pixel alpha for XRGB-like formats.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_ovl_adaptor.c`
- Purpose: pseudo-device that composes ETHDR, MDP RDMA, MERGE, and PADDING sub-blocks into a single “OVL adaptor” abstraction for VDO1-style pipelines.
- Important symbols/config: `comp_matches[]` maps adaptor-local IDs to DDP component IDs and callback tables; `mtk_ovl_adaptor_layer_config()` splits layers wider than `1920` into dual-pipe left/right RDMA paths and feeds them through merge plus ETHDR.
- Dependencies/integration: tightly coupled to `mtk_merge_*`, `mtk_mdp_rdma_*`, `mtk_ethdr_*`, `mtk_mmsys_*`, DRM component framework, and the master DRM driver which spawns this pseudo-platform-device when `DDP_COMPONENT_DRM_OVL_ADAPTOR` appears in a built path.
- Risks: clock-enable unwind is buggy in visible code: on failure it calls `clk_disable` on the stale `comp` variable instead of each earlier component; component discovery walks `dev->parent->parent->of_node->parent`, which is topology-sensitive and fragile; connect/disconnect routes are hard-coded and only cover the expected adaptor graph.
- Study notes: this file is orchestration glue, not a hardware block driver; power/clock/mode-valid/vblank are proxied to whichever child component actually owns that responsibility.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_rdma.c`
- Purpose: display RDMA block driver that fetches framebuffer memory into the display pipeline, with IRQ-driven vblank notification and FIFO threshold configuration.
- Important symbols/config: `struct mtk_disp_rdma_data` mainly carries `fifo_size` and supported formats; `mtk_rdma_config()` programs size and underflow threshold; `rdma_fmt_convert()` maps DRM formats to HW `MEM_MODE_INPUT_FORMAT_*` values and swap bits.
- Dependencies/integration: uses DRM plane state for the single fetch layer, CMDQ/MMIO helpers, and optional DT property `mediatek,rdma-fifo-size` to override built-in FIFO size.
- Risks: only one layer is supported (`mtk_rdma_layer_nr() == 1`); visible code only handles packed RGB/YUV formats; YUV enables a fixed BT.601-to-RGB matrix, so there is no visible colorspace selection beyond `UYVY`/`YUYV`.
- Study notes: `mtk_rdma_layer_config()` is the key data path: memory format setup, optional YUV matrix enable, start address/pitch programming, GMC setting, then forcing memory mode in `GLOBAL_CON`.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dp.c`
- Purpose: full MediaTek DP/eDP transmitter driver implementing DRM bridge, AUX channel, link training, video/audio setup, HPD handling, PHY calibration, and optional HDMI-codec audio exposure.
- Important symbols/config: `struct mtk_dp` is the central state; `struct mtk_dp_data` differentiates DP vs eDP and SoC-specific SMC/audio/efuse behavior; DT parsing requires endpoint `data-lanes` and `max-linkrate-mhz`; eFuse formats are SoC-specific arrays used to extract PHY calibration fields from NVMEM.
- Dependencies/integration: hooks into DRM bridge/connector/EDID/AUX APIs, DRM DP helpers for DPCD and training, Linux PHY, NVMEM, ARM SMC firmware calls, regmap MMIO, and optional `hdmi-codec`; it also registers a child `mediatek-dp-phy` platform device.
- Risks: the file embeds a lot of policy and hardware assumptions: training fallback heuristics, fixed 8bpc output, YUV422 bandwidth workaround, hard-coded AUX timing delays, and SMC-based mute control; mode validation depends on cached training capability state, so correctness relies on capability parsing having happened earlier.
- Study notes: useful reading order is AUX transfer path (`mtk_dp_aux_*`), training path (`mtk_dp_training`, `mtk_dp_train_cr`, `mtk_dp_train_eq`), then bridge enable/disable flow; eDP and external DP diverge significantly in probe, HPD, and power sequencing.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dp_reg.h`
- Purpose: register-offset and bitfield header for the DP/eDP driver, covering PHY, TOP, encoder, transport, and AUX blocks.
- Important symbols/config: register groups are laid out by block offset (`0x0`, `0x2000`, `0x3000`, `0x3200`, `0x3400`, `0x3600`); the header also carries SoC-specific audio divider encodings (`MT8195_*`, `MT8188_*`) and interrupt/status masks used by HPD and AUX code.
- Dependencies/integration: used exclusively by `mtk_dp.c` to keep register programming readable and to express packed fields via masks instead of magic numbers.
- Risks: this is a raw macro layer with overlapping variant-specific meanings, so using the wrong constant for a given SoC or block silently misprograms hardware; there is no type safety around block/field pairing.
- Study notes: grouping the macros by block is essential when tracing behavior; AUX and TRANS sections are especially important for link bring-up and debugging.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dpi.c`
- Purpose: DPI/DP-INTF bridge driver that programs display timings, pixel clocks, output bus format, polarity, YUV/RGB conversion, and optional direct-pin/test-pattern behavior.
- Important symbols/config: `struct mtk_dpi_conf` holds SoC quirks such as pixel-clock factor tables, supported output formats, register masks, `pixels_per_iter`, direct-pin support, and whether the block is clocked by HDMI; bridge atomic check converts negotiated media bus format into `bit_num`, `channel_swap`, `yc_map`, and `color_format`.
- Dependencies/integration: integrates as a DRM bridge plus simple encoder, uses pinctrl states (`sleep`/`default`), clocks (`engine`, `pixel`, `pll`), optional MMSYS format programming, and debugfs for internal test pattern control.
- Risks: manual `refcount`-based power management is easy to misuse; test-pattern debugfs input validation uses unsigned variables with dead `en < 0` / `type < 0` checks; comment says YUV422 matrix choice depends on height, but code tests `mode.hdisplay <= 720`, which looks inconsistent.
- Study notes: `mtk_dpi_set_display_mode()` is the main programming sequence; SoC configs at the bottom explain why the same driver handles classic DPI and newer DP interface blocks.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_dpi_regs.h`
- Purpose: register and bitfield definitions for MediaTek DPI and DPINTF timing/output blocks.
- Important symbols/config: defines control/status/timing registers (`DPI_CON`, `DPI_OUTPUT_SETTING`, `DPI_SIZE`, porch/sync registers), plus variant-specific bits for DPI vs DPINTF (`DPI_INPUT_2P_EN`, `DPINTF_INPUT_2P_EN`, alternate masks/shifts).
- Dependencies/integration: consumed by `mtk_dpi.c` for all low-level programming, including test-pattern debugfs support.
- Risks: several macros intentionally overload the same register space for different IP generations; correct interpretation depends on `mtk_dpi_conf`, so header use without matching config data is error-prone.
- Study notes: the header mirrors the main driver structure well: output settings, framebuffer/timing geometry, color limits, matrix selection, then pattern/debug support.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_drm_drv.c`
- Purpose: top-level MediaTek DRM master driver that discovers DDP components, builds display pipelines, binds subdrivers through the component framework, creates CRTCs, and registers the DRM device.
- Important symbols/config: per-SoC `mtk_mmsys_driver_data` instances define hard-coded or graph-built `main_path`/`ext_path`/`third_path`, connector routes, and min/max geometry constraints; `mtk_drm_of_ddp_path_build_*()` can replace hard-coded paths with devicetree graph-derived ones.
- Dependencies/integration: central glue for all visible subdrivers (`gamma`, `merge`, `ovl`, `rdma`, `dpi`, `dsi`, `ethdr`, `mdp-rdma`, `padding`), DRM GEM DMA/fbdev helpers, runtime PM, display mutex lookup, and the synthetic OVL adaptor platform device.
- Risks: multi-MMSYS coordination is complex and stateful; pipeline discovery depends on correct graph topology and final-output validation; the driver assumes only some block types self-register as components while others are initialized inline through `mtk_ddp_comp_init()`.
- Study notes: `mtk_drm_probe()` handles discovery and component matching, `mtk_drm_bind()` turns multiple MMSYS instances into one DRM device, and `mtk_drm_kms_init()` is where real DRM objects and CRTCs are created.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_drm_drv.h`
- Purpose: shared header for MediaTek DRM master/subdriver coordination.
- Important symbols/config: defines synthetic component IDs (`DDP_COMPONENT_DRM_OVL_ADAPTOR`), CRTC path enum, route descriptors, `struct mtk_mmsys_driver_data`, and `struct mtk_drm_private` holding per-MMSYS component nodes, component descriptors, mutex device, and cross-MMSYS links.
- Dependencies/integration: included by the block drivers in this subset so they can reference shared private data, component IDs, and external platform driver declarations.
- Risks: the header tightly couples many subdrivers to one private layout; fields like `suspend_state` and `mbox_index` exist but are not exercised in the visible subset, so understanding full lifecycle requires code outside this prompt.
- Study notes: this header is the control-plane schema for the rest of the directory; reading it before `mtk_drm_drv.c` makes the multi-MMSYS and pseudo-component mechanics much easier to follow.
