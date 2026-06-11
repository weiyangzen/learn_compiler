## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_ttm.c`
Implements LSDC GEM/TTM buffer-object management: domain/placement selection, TT allocation/population, BO moves, pin/unpin, kmap/clear, kernel-pinned helpers, TTM init/fini, and debugfs exposure. Key integration points are `struct ttm_device_funcs lsdc_bo_driver`, `lsdc_bo_create*()`, and `lsdc_ttm_init()` against DRM GEM/TTM core plus `lsdc_device` VRAM/GTT accounting; study the domain transitions in `lsdc_bo_move()` and `lsdc_bo_evict_flags()`, and note visible risks such as hardcoded 512 MiB GTT, `lsdc_bo_clear()` ignoring `lsdc_bo_kmap()` failure, and GPU offsets being valid only for pinned non-SYSTEM BOs.

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_ttm.h`
Defines the LSDC TTM-facing ABI: domain bits (`LSDC_GEM_DOMAIN_*`), `struct lsdc_bo`, conversion helpers (`to_lsdc_bo()`, `gem_to_lsdc_bo()`), and the BO/TTM API exported to the rest of the driver. The struct shows what state is locally tracked beyond TTM (`sharing_count`, `kmap`, cached placement array, aligned `size`); study this header first to understand ownership and lifetime expectations in `lsdc_ttm.c`.

## `sources/bpf-next/drivers/gpu/drm/mcde/Kconfig`
Build-time enablement for the ST-Ericsson MCDE DRM driver as `CONFIG_DRM_MCDE`, constrained to DRM+CMA+OF+COMMON_CLK and ARM/COMPILE_TEST. It selects the GEM DMA/simple KMS/bridge/DSI stack the C sources rely on; the help text confirms the module name `mcde_drm`.

## `sources/bpf-next/drivers/gpu/drm/mcde/Makefile`
Aggregates the MCDE driver into `mcde_drm.o` from `mcde_drv.o`, `mcde_dsi.o`, `mcde_clk_div.o`, and `mcde_display.o`. The object list mirrors the runtime split: core platform/DRM glue, DSI host/bridge, clock-divider provider, and display-pipeline programming.

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_clk_div.c`
Implements two internal FIFO clock-divider providers (`fifoa`, `fifob`) via the common clock framework, backed by MCDE `CR[A/B]1` registers. Important symbols are `mcde_clk_div_choose_div()`, `mcde_clk_div_set_rate()`, and `mcde_init_clock_divider()`; integration is through `mcde->lcd_clk` as parent and `mcde->fifoa_clk`/`fifob_clk` consumed by `mcde_display.c`, with visible caveats like fixed parent selection, no disable op, and a likely edge-case around the excluded maximum divisor in the search loop.

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_display.c`
Programs the MCDE display pipeline used by DRM simple display pipe: IRQ handling, mode checking, EXTSRC/overlay/channel/FIFO/formatter setup, DSI vs DPI path selection, enable/disable/update/vblank hooks, and framebuffer address kicks. The active configuration is effectively a single-pipe `EXTSRC0 -> OVL0 -> CH0 -> FIFO A -> formatter` design driven from `mcde_display_init()`; study `mcde_display_enable()` and the helper families (`mcde_configure_*()`), and note risks from hardcoded pipeline choices, exact-pitch requirement, limited bus/pixel-format handling, magic timing/watermark constants, and ignored `mcde_configure_extsrc()` return values.

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_display_regs.h`
Provides the MCDE display-engine register map and bit definitions: interrupts, external source, overlays, channels, FIFO control, TV/DPI timing, sync configuration, and DSI formatter-side registers visible from the display block. This is the hardware ABI layer for `mcde_display.c`; useful study anchors are `MCDE_EXTSRCXCONF_*`, `MCDE_OVLX*`, `MCDE_CHNLX*`, `MCDE_CRX*`, and the formatter register families.

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_drm.h`
Shared MCDE driver header exposing top-level registers, `enum mcde_flow_mode`, `struct mcde`, and cross-file entry points for DSI/display/clock-divider code. It shows the central runtime state (`bridge`, `connector`, `pipe`, clocks, regulators, flow locks/counters, MMIO base), so it is the main map for how `mcde_drv.c`, `mcde_display.c`, and `mcde_dsi.c` collaborate.

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_drv.c`
Core platform/DRM driver: probes power/clocks/MMIO/IRQ, validates hardware revision, populates child DSI devices, builds the component graph, sets up mode_config and simple display pipe, registers the DRM device, and handles shutdown/unbind. Key integration points are `mcde_probe()`, `mcde_modeset_init()`, and the component master ops; visible risks/study notes are the strict single supported PID (`0x03000800`), invasive regulator power-cycling, first-bridge-wins output selection, and reliance on component registration order for DSI child discovery.

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_dsi.c`
Implements the MCDE DSI block as both a DRM bridge and a MIPI DSI host, including direct-command transfers, TE request/IRQ handling, video-mode timing programming, PLL/PHY bring-up, and component binding to the parent MCDE device. Important entry points are `mcde_dsi_host_transfer()`, `mcde_dsi_enable()/disable()`, `mcde_dsi_irq()`, and `mcde_dsi_bind()`; the visible limitations are explicit (`<=16` TX bytes, `<=4` RX bytes, only 1-2 lanes, only panel bridges supported, reset hardcoded to DSI0, many FIXME timing assumptions).

## `sources/bpf-next/drivers/gpu/drm/mcde/mcde_dsi_regs.h`
Defines the DSI controller register ABI used by `mcde_dsi.c`: main control, PHY control/status, command-mode/direct-command path, video timing/packet sizing, interrupt status/control, and identification registers. Study this alongside `mcde_dsi_setup_video_mode()` and `mcde_dsi_execute_transfer()` because those functions encode the most nontrivial register semantics.

## `sources/bpf-next/drivers/gpu/drm/mediatek/Kconfig`
Kconfig for the MediaTek DRM family: base KMS driver plus optional DP, HDMI common, HDMI, and HDMI v2 blocks. The base symbol selects the DMA GEM, KMS helper, bridge/panel/DSI infrastructure consumed across the `mtk_*` files.

## `sources/bpf-next/drivers/gpu/drm/mediatek/Makefile`
Build manifest for the MediaTek DRM stack: core display pipeline objects under `mediatek-drm.o`, plus separately linked HDMI common/HDMI/HDMIv2/DDC/DP modules keyed by config symbols. The file shows the architectural split between common KMS composition and optional output-side IP blocks.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_cec.c`
Despite the filename, this is a narrow HDMI hotplug/CEC-side interrupt helper: it maps registers, enables a clock, services threaded HPD/PORD interrupts, and exposes callback registration via `mtk_cec_set_hpd_event()` plus status query via `mtk_cec_hpd_high()`. Integration is with HDMI code through exported namespace symbols; study the IRQ clear sequence and note that this code does not implement full CEC messaging, keeps the clock enabled for the device lifetime, and treats HPD as `(PORD && HTPLG)`.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_cec.h`
Small public header exposing the MediaTek HPD/CEC helper API to sibling HDMI code. Its main value is documenting the callback-based integration contract and avoiding direct register dependencies outside `mtk_cec.c`.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_crtc.c`
Main MediaTek CRTC implementation: atomic state objects, DDP path power/clock/connect/start/stop, plane-to-component routing, vblank/page-flip completion, optional CMDQ-based deferred register programming, and connector-route output switching. Key study points are `struct mtk_crtc`, `mtk_crtc_ddp_hw_init()/fini()`, `mtk_crtc_update_config()`, and the atomic hooks; visible risks include complex lock/CMDQ concurrency, a suspicious `mtk_crtc_reset()` free path around `crtc->state`, and what looks like double removal of components/mutex membership in `mtk_crtc_ddp_hw_fini()`.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_crtc.h`
Exports the MediaTek CRTC API used elsewhere: creation, plane checks/disable, async update, and DMA-device lookup, plus shared BPC constants. It is mostly a narrow interface header; the real semantics live in `mtk_crtc.c` and `mtk_plane.h`.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_ddp_comp.c`
Implements the DDP component abstraction layer: common MMIO/CMDQ write helpers, generic mini-drivers for simple blocks (dither/dsc/od/postmask/ufoe), the static component-function dispatch table, path discovery helpers, and `mtk_ddp_comp_init()` device binding. This file is the glue between SoC-specific component IDs and generic CRTC logic; study `mtk_ddp_matches[]`, `mtk_find_possible_crtcs()`, and the `mtk_ddp_write*()` helpers, noting that some components use dedicated drivers while others are serviced through generic `mtk_ddp_comp_dev` state installed here.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_ddp_comp.h`
Defines the DDP component interface: type enum, `struct mtk_ddp_comp`, large `struct mtk_ddp_comp_funcs` vtable, and inline wrappers used everywhere else. This header is the key abstraction boundary for MediaTek display composition; understanding which callbacks are optional explains many conditionals in `mtk_crtc.c` and `mtk_ddp_comp.c`.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_aal.c`
Driver for the AAL block, here used for size programming and optional gamma LUT upload depending on SoC match data. Important symbols are `mtk_aal_config()`, `mtk_aal_gamma_get_lut_size()`, and `mtk_aal_gamma_set()`; integration is via the component framework and the DDP vtable, with notable details that gamma is only enabled on some compatibles and LUT writes use direct MMIO rather than CMDQ.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_ccorr.c`
Driver for the CCORR color-correction block, providing size/config/start/stop and CTM upload from DRM color-management state. `mtk_ccorr_ctm_set()` is the important path: it converts DRM S31.32 coefficients into hardware fixed-point width selected by SoC match data (`matrix_bits`), then writes five coefficient registers; study this when tracing color-management support.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_color.c`
Minimal DISP_COLOR block driver: enable clock, program width/height, and start the block in bypass/sequence-select mode. It has almost no policy beyond SoC-specific register offsets (`color_offset`), so its role is mainly to keep the path configured and alive inside the DDP chain.

## `sources/bpf-next/drivers/gpu/drm/mediatek/mtk_disp_drv.h`
Shared prototype header for the MediaTek display sub-block drivers and related helpers (AAL, CCORR, COLOR, DSI/DPI, gamma, merge, OVL, RDMA, padding, etc.). It is useful as a cross-reference index for which component callbacks exist in the wider driver family, especially when mapping `mtk_ddp_comp_funcs` entries back to concrete implementations.
