## `sources/bpf-next/drivers/gpu/drm/meson/meson_dw_hdmi.c`
- Purpose: Meson-specific glue for Synopsys DesignWare HDMI TX. It owns MMIO access quirks, PHY programming, HPD interrupt handling, clock/reset/regulator setup, and binds the DW HDMI bridge into the Meson DRM component graph.
- Key symbols/config: `struct meson_dw_hdmi`, SoC-specific `struct meson_dw_hdmi_data`, TOP/DWC accessors (`dw_hdmi_*_read/write`), PHY callbacks in `meson_dw_hdmi_phy_ops`, IRQ handlers, `meson_dw_hdmi_init()`, and OF match table entries for `gxbb/gxl/gxm/g12a`. `meson_dw_hdmi_regmap_config` exposes DWC register access as an 8-bit regmap over 32-bit register addresses.
- Dependencies/integration: Depends on `meson_drm` state (`priv->hhi`, `priv->io_base`, `priv->venc`), reset controls, clocks, optional `hdmi` regulator, and the DW HDMI core (`dw_hdmi_probe`, PHY ops, HPD notify). Uses `meson_dw_hdmi.h` TOP register definitions plus VPU/VENC registers from `meson_registers.h`.
- Risks/study notes: Many hard-coded PHY register sequences are SoC and bandwidth specific; unsupported 2K/4K, scrambling, HDCP, and CEC are explicitly called out. TOP/DWC access sequencing relies on write-twice/read-twice quirks guarded by a global spinlock. HPD/core interrupt decoding is sparse and HDCP interrupts are ignored. Good follow-up traces are `dw_hdmi_phy_init()` and how `priv->venc.hdmi_use_enci` is set elsewhere.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_dw_hdmi.h`
- Purpose: Register map and bit definitions for the Meson HDMI TOP block, separate from the DW HDMI core.
- Key symbols/config: SW reset, clock control, HPD filter, interrupt mask/status/clear bits, TMDS pattern registers, BIST control, status register `HDMITX_TOP_STAT0`, and helper interrupt bit macros like `HDMITX_TOP_INTR_HPD_RISE`.
- Dependencies/integration: Included by `meson_dw_hdmi.c`; constants directly drive HPD setup, PHY/TMDS pattern loading, reset, and interrupt ack/unmask paths.
- Risks/study notes: Comments document G12A-only bit semantics and reserved-bit defaults; callers must preserve undocumented/reserved bits correctly. This file is the authoritative reference for TOP offsets used by both indirect and direct MMIO access paths.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_dw_mipi_dsi.c`
- Purpose: Meson wrapper around the DW MIPI DSI host/controller for G12A-class hardware, managing top-level reset/clocking and the external D-PHY.
- Key symbols/config: `struct meson_dw_mipi_dsi`, `meson_dw_mipi_dsi_hw_init()`, D-PHY ops (`dw_mipi_dsi_phy_init/power_on/power_off/get_lane_mbps/get_timing/get_esc_clk_rate`), host attach/detach, and platform probe/remove.
- Dependencies/integration: Uses Linux PHY API, CCF clocks (`bit`, `px`), reset control `top`, DW MIPI DSI core (`dw_mipi_dsi_probe`), MIPI DSI device format/lanes, and top-register definitions from `meson_dw_mipi_dsi.h`. Integrates with encoder-side glue in `meson_encoder_dsi.c`.
- Risks/study notes: Timing tables are minimal and keyed only on `hdisplay`; unsupported formats are rejected except RGB888/RGB666. Bit clock exclusivity is acquired in init and released only on power-off, so lifecycle ordering matters. Probe has an explicit `-EIO` to `-EPROBE_DEFER` workaround for early clock lock failures.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_dw_mipi_dsi.h`
- Purpose: Register offsets and bitfield definitions for the Meson DSI top block sitting around the DW MIPI DSI core.
- Key symbols/config: SW reset bits, clock gate bits, top control register color-mode/packing selectors, VENC input width constants, DPI color format constants, and interrupt/memory power-down register offsets.
- Dependencies/integration: Used by `meson_dw_mipi_dsi.c` to reset the DSI wrapper, enable sys/pixel clocks, power up SRAM, and program DPI/VENC color ordering.
- Risks/study notes: Most documented fields are unused here; only a subset is programmed. The comments matter because the driver writes composed values with `FIELD_PREP`, so width/order mismatches would misconfigure panel output.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_cvbs.c`
- Purpose: DRM bridge/encoder for composite video output, exposing fixed PAL/NTSC modes and programming the analog VDAC path.
- Key symbols/config: `struct meson_encoder_cvbs`, global `meson_cvbs_modes[]`, `meson_cvbs_get_mode()`, bridge funcs for mode validation/get_modes/atomic enable-disable, and probe/remove routines.
- Dependencies/integration: Calls `meson_venci_cvbs_mode_set()` and `meson_vclk_setup(...MESON_VCLK_TARGET_CVBS...)`; uses DT graph port 0 to find the downstream composite connector bridge, then creates a `drm_bridge_connector`.
- Risks/study notes: Mode support is intentionally hardcoded to two interlaced SD timings. Analog register programming differs by SoC (`GXBB`, `GXL/GXM`, `G12A`) with magic values and no abstraction. If the remote DT bridge is absent, probe silently returns success with no CVBS output.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_cvbs.h`
- Purpose: Public declarations for the CVBS encoder glue and the small mode descriptor used to pair DRM timings with ENCI programming tables.
- Key symbols/config: `struct meson_cvbs_mode`, `MESON_CVBS_MODES_COUNT`, `meson_cvbs_modes[]`, `meson_encoder_cvbs_probe/remove()`.
- Dependencies/integration: Ties `meson_encoder_cvbs.c` to VENC mode data (`struct meson_cvbs_enci_mode`) defined elsewhere.
- Risks/study notes: The header is thin; the main thing to verify elsewhere is the ENCI mode table objects referenced by `meson_cvbs_modes`.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_dsi.c`
- Purpose: DRM encoder bridge that connects Meson ENCL/VENC output to the DW MIPI DSI transceiver bridge.
- Key symbols/config: `struct meson_encoder_dsi`, bridge attach, atomic enable/disable, and probe/remove. Atomic enable programs ENCL mode, gamma, test/VFIFO bits, and disables an OSD matrix path.
- Dependencies/integration: Uses `meson_venc_mipi_dsi_mode_set()`, `meson_encl_load_gamma()`, and direct writes to ENCL/VPP registers. DT graph port 2 is treated as the DSI transceiver endpoint.
- Risks/study notes: No mode validation here; it assumes downstream DSI/DW-MIPI logic will constrain modes. Register programming is terse and hardware-specific, especially toggling `VPP_WRAP_OSD1_MATRIX_EN_CTRL`. The comment documents the expected final bridge chain and is a good topology anchor.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_dsi.h`
- Purpose: Export probe/remove entry points for the DSI encoder bridge.
- Key symbols/config: `meson_encoder_dsi_probe()` and `meson_encoder_dsi_remove()`.
- Dependencies/integration: Consumed by the main Meson DRM driver when assembling encoder blocks.
- Risks/study notes: No data structures or policy here; all behavior is in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_hdmi.c`
- Purpose: DRM encoder bridge that programs Meson-side HDMI/VENC/VCLK routing in front of the DW HDMI transceiver bridge, including CEC notifier hookup and bus-format negotiation.
- Key symbols/config: `struct meson_encoder_hdmi`, `meson_encoder_hdmi_set_vclk()`, mode validation, atomic enable/disable, input bus format negotiation, HDR metadata-triggered mode change, HPD/CEC handling, and probe/remove.
- Dependencies/integration: Sits upstream of `meson_dw_hdmi.c`; uses `meson_venc_hdmi_mode_set`, `meson_vclk_setup`, VPU HDMI format/setting registers, DT graph port 1, `drm_bridge_connector`, and CEC notifier APIs. It relies on bridge state `output_bus_cfg.format` to choose YUV444/422/420 output wiring.
- Risks/study notes: Clock calculations combine VIC, YUV420 halving, double-clock interlaced modes, and VENC repetition; this is a high-risk area for off-by-two mistakes. Connector is forced to `max_bpc 8` and `ycbcr_420_allowed = true`. EDID-to-CEC physical address handling is explicitly marked FIXME because it re-reads EDID in HPD notify instead of using canonical connector update flow.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_encoder_hdmi.h`
- Purpose: Export probe/remove entry points for the HDMI encoder bridge.
- Key symbols/config: `meson_encoder_hdmi_probe()` and `meson_encoder_hdmi_remove()`.
- Dependencies/integration: Used by the parent Meson DRM driver to instantiate HDMI output support.
- Risks/study notes: No policy here; useful mainly as the integration surface for the top-level driver.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_osd_afbcd.c`
- Purpose: AFBC decoder backend implementations for OSD planes, with one path for Amlogic’s GXM decoder and one for the ARM Mali AFBC decoder on G12A.
- Key symbols/config: SoC-specific helpers for supported format checks, pixel format translation, reset/init/enable/disable/setup, and exported ops tables `meson_afbcd_gxm_ops` / `meson_afbcd_g12a_ops`.
- Dependencies/integration: Consumed by `meson_plane.c` through `priv->afbcd.ops`; uses many AFBC/MAFBC register definitions from `meson_registers.h` and RDMA helpers on G12A. G12A setup writes header/output buffer addresses, geometry, and stride into surface-0 registers.
- Risks/study notes: Format support is intentionally narrow; several comments say “TOFIX” for missing formats. GXM path contains undocumented magic (`0xe4 << 24` in `CHROMA_PTR`). G12A depends on RDMA replay for synchronized swaps, so ordering with plane enable/disable matters.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_osd_afbcd.h`
- Purpose: Declares the AFBC decoder operation table used by plane code and the fixed internal output address used by G12A decode-to-memory flow.
- Key symbols/config: `MESON_G12A_AFBCD_OUT_ADDR`, `struct meson_afbcd_ops`, and exported ops instances for GXM/G12A.
- Dependencies/integration: Central contract between AFBCD implementations and primary plane code.
- Risks/study notes: The ops contract is intentionally low-level; callers must set `priv->afbcd.modifier/format` and OSD geometry before invoking setup.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_overlay.c`
- Purpose: Implements the VD1 overlay plane for video/YUV content, including linear formats and Amlogic FBC-compressed YUV420 variants, plus scaler state derivation.
- Key symbols/config: `struct meson_overlay`, `meson_overlay_atomic_check()`, large `meson_overlay_setup_scaler_params()`, `meson_overlay_atomic_update()/disable()`, supported format/modifier lists, and plane creation.
- Dependencies/integration: Writes into `priv->viu` shadow state used by lower-level VIU/VPP programming; uses DMA GEM helpers to fetch plane addresses, Meson compatibility checks, and many VD/AFBC/VPP register field macros. Advertises itself as an always-back overlay with zpos 0.
- Risks/study notes: The scaler math is dense and sensitive to cropping, interlace, and AFBC block alignment; there are suspicious axis mixups (`vd_* += crop_left`, `hd_* += crop_top`) worth reviewing carefully. AFBC support here is Amlogic FBC, distinct from ARM AFBC used by OSD planes. State updates occur under `event_lock`, so understanding when shadow registers are committed elsewhere is important.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_overlay.h`
- Purpose: Export creator for the overlay plane.
- Key symbols/config: `meson_overlay_create(struct meson_drm *priv)`.
- Dependencies/integration: Used by top-level DRM setup to instantiate VD1 as an overlay plane.
- Risks/study notes: No extra behavior in the header.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_plane.c`
- Purpose: Implements the primary OSD plane, including linear RGB formats and optional ARM AFBC decode path on GXM/G12A, plus OSD scaler programming.
- Key symbols/config: `struct meson_plane`, atomic check/update/disable, AFBC modifier validation, `meson_g12a_afbcd_line_stride()`, supported format lists, SoC-specific modifier tables, and plane creation.
- Dependencies/integration: Depends on `priv->afbcd.ops` from `meson_osd_afbcd.c`, VIU shadow state in `priv->viu`, GEM DMA helpers, and compatibility checks for `GXBB/GXL/GXM/G12A`. It drives AFBC enablement by setting `priv->viu.osd1_afbcd` and AFBCD metadata before lower layers program registers.
- Risks/study notes: Scaling policy only allows upscaling up to 5x and otherwise no downscaling on the primary plane. AFBC modifier acceptance is strict and SoC dependent. Much of the function is state staging rather than immediate MMIO, so study should continue into the commit path that flushes `priv->viu` fields to hardware.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_plane.h`
- Purpose: Export creator for the primary plane.
- Key symbols/config: `meson_plane_create(struct meson_drm *priv)`.
- Dependencies/integration: Hook for top-level DRM initialization.
- Risks/study notes: Header is declarative only.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_rdma.c`
- Purpose: Small helper for the VPU register-DMA engine, letting the driver queue register writes and replay them on VSYNC.
- Key symbols/config: `meson_rdma_init/free/setup/stop/reset`, private `meson_rdma_writel()`, synchronized write helper `meson_rdma_writel_sync()`, and `meson_rdma_flush()`. A fixed 4 KiB coherent buffer is used as descriptor storage.
- Dependencies/integration: Used by G12A AFBC code to atomically stage MAFBC register writes. Relies on RDMA register definitions from `meson_registers.h` and `priv->rdma` storage inside `meson_drm`.
- Risks/study notes: Only channel 1 is used; there is no IRQ handling and overflow just warns once. `flush()` assumes at least one queued entry; callers should avoid empty flushes. Descriptor format is hardcoded as register/value pairs.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_rdma.h`
- Purpose: Public API for the minimal RDMA helper layer.
- Key symbols/config: init/free/setup/reset/stop plus `meson_rdma_writel_sync()` and `meson_rdma_flush()`.
- Dependencies/integration: Included by AFBC and potentially other VPU sub-blocks needing synchronized register replay.
- Risks/study notes: No abstraction beyond register write replay; users need to understand channel-1/VSYNC semantics from the `.c`.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_registers.h`
- Purpose: Central hardware register and bitfield catalog for Meson DRM/VPU blocks, plus helper `_REG()` and `writel_bits_relaxed()`.
- Key symbols/config: Large register namespace covering VPP, VIU, VENC, RDMA, HDMI, AFBC, OSD blend/scalers, LCD timing, and more. The `_REG(reg)` macro encodes the “register index << 2” addressing convention used throughout the driver.
- Dependencies/integration: Nearly every source file in this subset depends on it for symbolic register access. It is effectively the ABI between driver code and the hardware MMIO map.
- Risks/study notes: This file mixes multiple SoC generations and blocks in one namespace, so using the wrong symbol on the wrong compatible is easy. Several fields/macros embed policy assumptions; tracing actual register consumers is necessary before refactoring.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_vclk.c`
- Purpose: Video clock generation logic for CVBS and HDMI/DMT outputs, programming the HDMI PLL, VID PLL divider, downstream VCLK/VCLK2 dividers, and encoder/HDMI-TX clock routing.
- Key symbols/config: `meson_vid_pll_set()`, `meson_venci_cvbs_clock_config()`, HDMI PLL parameter helpers (`meson_hdmi_pll_*`), static `params[]` table for supported VIC-like frequencies, frequency validation exports, and `meson_vclk_setup()`.
- Dependencies/integration: Called by CVBS and HDMI encoder code; writes HHI register map through `priv->hhi` and checks `meson_vpu_is_compatible()` and `priv->limits`. Uses `regmap_read_poll_timeout` to wait for PLL lock.
- Risks/study notes: This is one of the highest-risk files because it mixes hardcoded per-SoC PLL recipes, fractional clock derivation, alternate 1000/1001 clocks, and output-divider routing. DMT uses a generic PLL search path; VIC modes prefer table-driven known-good parameters. Missing support for some 2K/4K 10-bit paths is explicitly documented.

## `sources/bpf-next/drivers/gpu/drm/meson/meson_vclk.h`
- Purpose: Public interface for video clock validation/setup.
- Key symbols/config: VCLK targets (`CVBS`, `HDMI`, `DMT`), `MESON_VCLK_CVBS`, and declarations for `meson_vclk_dmt_supported_freq()`, `meson_vclk_vic_supported_freq()`, and `meson_vclk_setup()`.
- Dependencies/integration: Consumed by encoder drivers to validate modes and program clocks.
- Risks/study notes: The API passes multiple derived frequencies (`phy`, `vclk`, `venc`, `dac`) rather than a single mode object, so callers must compute consistent values before invoking it.
