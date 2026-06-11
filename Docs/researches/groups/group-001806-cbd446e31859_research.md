## `sources/bpf-next/drivers/gpu/drm/sti/sti_vtg.c`
- Purpose: STMicroelectronics VTG (video timing generator) platform driver that programs timing registers, exposes helper math for pixel/line numbering, and emits top/bottom field events through a raw notifier chain.
- Important symbols: `struct sti_vtg`, `struct sti_vtg_sync_params`, `vtg_regs_offs[]`, delay constants (`HDMI_DELAY`, `DVO_DELAY`, `AWG_DELAY_*`), register programming helpers `vtg_set_output_window()`, `vtg_set_hsync_vsync_pos()`, `vtg_set_mode()`, IRQ handlers `vtg_irq()` / `vtg_irq_thread()`.
- Dependencies: Linux platform/of/IRQ/notifier APIs, DRM mode structs/flags, memory-mapped IO via `readl/writel`, local interface from `sti_vtg.h` and `sti_drv.h`.
- Integration role: clients locate the block with `of_vtg_find()`, call `sti_vtg_set_config()` with a `drm_display_mode`, and register for field notifications with `sti_vtg_register_client()`; probe binds the MMIO region and threaded IRQ.
- Risks: most programming paths explicitly assume progressive scan (“Only progressive supported for now”), yet `sti_vtg_get_line_number()` still has interlace handling; negative delay handling mixes signed temporaries with unsigned register packing and needs careful review if new outputs or interlaced modes are added.
- Study notes: VTG sync outputs are hard-wired to four IDs (`HDMI`, `HDDCS`, `HDF`, `DVO`) with per-output phase offsets; threaded IRQ converts raw status into `VTG_TOP_FIELD_EVENT` vs `VTG_BOTTOM_FIELD_EVENT` and passes the stored `drm_crtc *` as notifier data.

## `sources/bpf-next/drivers/gpu/drm/sti/sti_vtg.h`
- Purpose: public interface for the STI VTG block.
- Important symbols: event IDs `VTG_TOP_FIELD_EVENT` / `VTG_BOTTOM_FIELD_EVENT`, sync output IDs `VTG_SYNC_ID_*`, opaque `struct sti_vtg`, and exported helpers for config, notifier registration, and timing math.
- Dependencies: forward declarations only; consumers need DRM mode/CRTC and notifier types.
- Integration role: provides the small ABI between the VTG driver and the rest of the STI DRM pipeline.
- Risks: API exposes `struct drm_display_mode` by value in `sti_vtg_get_line_number()` / `sti_vtg_get_pixel_number()`, which is stable here but slightly unusual compared with pointer-based kernel helpers.
- Study notes: header confirms that event delivery is notifier-based, not DRM-vblank based.

## `sources/bpf-next/drivers/gpu/drm/stm/Kconfig`
- Purpose: Kconfig entry points for STM32 DRM support and optional DSI/LVDS bridge drivers.
- Important symbols/config: `CONFIG_DRM_STM`, `CONFIG_DRM_STM_DSI`, `CONFIG_DRM_STM_LVDS`; `DRM_STM` depends on `DRM`, `COMMON_CLK`, and `ARCH_STM32 || COMPILE_TEST`, and selects helper subsystems such as `DRM_GEM_DMA_HELPER`, `DRM_PANEL_BRIDGE`, and `VIDEOMODE_HELPERS`.
- Dependencies: build-time only; optional DSI selects `DRM_DW_MIPI_DSI`, LVDS depends on `DRM_STM`.
- Integration role: controls which objects from `drivers/gpu/drm/stm/Makefile` get built and whether the STM DRM core includes DSI/LVDS output support.
- Risks: `DRM_STM_DSI` and `DRM_STM_LVDS` are independent tristates, so runtime output availability depends on DT plus separate module selection.
- Study notes: module names documented here are `stm-drm` and `lvds`; useful for tracing expected loadable artifacts.

## `sources/bpf-next/drivers/gpu/drm/stm/Makefile`
- Purpose: maps STM DRM Kconfig options to object composition.
- Important symbols/config: `stm-drm-y := drv.o ltdc.o`; optional objects `dw_mipi_dsi-stm.o` and `lvds.o`; `obj-$(CONFIG_DRM_STM)` emits `stm-drm.o`.
- Dependencies: Kconfig symbols from the same directory.
- Integration role: shows that the core STM DRM device is only `drv.c + ltdc.c`, while DSI and LVDS are separate platform drivers/modules.
- Risks: none in logic, but linkage split means cross-file symbols must stay exported only where needed through headers, not static assumptions.
- Study notes: useful high-level decomposition of the STM stack: DRM core, LTDC engine, optional Synopsys DSI wrapper, optional LVDS bridge.

## `sources/bpf-next/drivers/gpu/drm/stm/drv.c`
- Purpose: top-level STM32 DRM platform driver that allocates the DRM device, initializes mode_config, delegates hardware setup to LTDC, and wires suspend/resume.
- Important symbols: `drv_driver` (`DRIVER_MODESET | DRIVER_GEM | DRIVER_ATOMIC`), custom dumb-buffer allocator `stm_gem_dma_dumb_create()` with 128-byte pitch / 4-line height alignment, `drv_load()` / `drv_unload()`, PM callbacks, DT match table with per-SoC `ltdc_plat_data`.
- Dependencies: DRM DMA GEM/fbdev helpers, atomic helpers, runtime PM, aperture removal, and the LTDC backend defined in `ltdc.h`.
- Integration role: this is the master driver for `"st,stm32-ltdc"` compatible nodes; it creates the DRM device, invokes `ltdc_load()`, registers with DRM core, and starts a simple client with default `RGB565`.
- Risks: `dma_set_coherent_mask()` return value is ignored; runtime/system suspend stores state in `ldev->suspend_state` and assumes no double-suspend; max framebuffer size is fixed at `2048x2048` regardless of later SoC capabilities.
- Study notes: SoC differentiation is intentionally small here: only `pad_max_freq_hz` is passed in from match data, with most capability discovery deferred to LTDC register probing.

## `sources/bpf-next/drivers/gpu/drm/stm/dw_mipi_dsi-stm.c`
- Purpose: STM wrapper around Synopsys DesignWare MIPI DSI host, including STM-specific PLL/PHY programming and an internal exported pixel clock.
- Important symbols: `struct dw_mipi_dsi_stm`, register definitions for wrapper/PLL, PLL search helpers `dsi_pll_get_params()` / `dsi_pll_get_clkout_khz()`, custom `clk_ops` for `txbyte_clk`, DSI PHY ops (`init`, `power_on/off`, `get_lane_mbps`, `get_timing`), mode validator `dw_mipi_dsi_stm_mode_valid()`.
- Dependencies: DW MIPI DSI bridge library (`dw_mipi_dsi_probe/remove`), Linux clk/regulator/PM APIs, DRM MIPI DSI helpers, display mode validation enums, MMIO polling.
- Integration role: bound as `"st,stm32-dsi"` platform driver; it supplies a `dw_mipi_dsi_plat_data` with STM-specific PHY callbacks so the generic DW host can attach into the STM display pipeline.
- Risks: several timeout/error paths log and continue instead of failing (`REGU`, `PLL` waits); `dsi_pll_get_params()` returns success even if only the initial zeroed params remain; lane clock clamping can silently alter requested timings.
- Study notes: non-burst `mode_valid()` is the most policy-heavy part: it checks achievable pixel clock tolerance, DSI short-packet porch constraints, and whether LP transitions fit in HFP/HBP.

## `sources/bpf-next/drivers/gpu/drm/stm/ltdc.c`
- Purpose: main LTDC display controller implementation for STM32 SoCs, covering mode setting, plane programming, interrupt/vblank/CRC handling, YCbCr conversion, and per-hardware-version capability discovery.
- Important symbols: extensive register map/macros; capability tables `ltdc_pix_fmt_*`, `ltdc_drm_fmt_*`, `ltdc_layer_regs_*`; helpers `ltdc_get_caps()`, `ltdc_plane_atomic_update()`, `ltdc_crtc_mode_set_nofb()`, `ltdc_irq*()`, and PM helpers `ltdc_suspend()` / `ltdc_resume()`.
- Dependencies: DRM atomic/plane/CRTC/bridge/panel/of helpers, DMA GEM helpers, regmap, clocks, reset, runtime PM, media bus format definitions, and platform data from `drv.c`.
- Integration role: this is the hardware-specific heart of `stm-drm`: `drv.c` allocates `struct ltdc_device`, then `ltdc_load()` discovers outputs from DT, sets up encoder/bridge links, maps registers, derives capabilities from hardware ID, registers IRQs, creates planes/CRTC, and enables runtime PM.
- Risks: hardware-version branching is dense and central; bugs here can mis-size register offsets or supported formats. Several YCbCr/logging paths use `drm_err()` even for fallback/default behavior. Plane updates cast DMA addresses to `u32`, so support is intentionally limited to 32-bit DMA addressing.
- Study notes: shadow-register behavior differs materially across generations (`plane_reg_shadow`), so flush/disable paths bifurcate. Version `0x0401xx` adds the major feature jump: flexible pixel formats, YCbCr in/out, CRC, dynamic z-order, rotation, and FIFO threshold support.

## `sources/bpf-next/drivers/gpu/drm/stm/ltdc.h`
- Purpose: shared LTDC type definitions and external function declarations.
- Important symbols: `struct ltdc_caps`, `struct ltdc_device`, `struct ltdc_plat_data`, `LTDC_MAX_LAYER`, and PM/load entry points.
- Dependencies: kernel scalar types plus external DRM/clk/regmap types through consumers.
- Integration role: header binds together `drv.c` and `ltdc.c`, especially via `dev_private` storage and SoC match data (`pad_max_freq_hz`).
- Risks: `struct ltdc_caps` mixes hardware properties, software feature flags, and policy limits; changes must stay synchronized with register tables in `ltdc.c`.
- Study notes: the device state tracks IRQ counters, runtime suspend state, CRC control, and per-plane FPS counters used by debug state printing.

## `sources/bpf-next/drivers/gpu/drm/stm/lvds.c`
- Purpose: LVDS bridge/PHY driver for STM32MP25, including PHY PLL programming, custom pixel clock provider, LVDS link-mode configuration, and optional panel connector creation.
- Important symbols: `struct stm_lvds`, `struct lvds_phy_info`, PHY register offset tables for primary/secondary PHYs, JEIDA/VESA bitmaps, PLL helpers `lvds_pll_get_params()` / `lvds_pll_config()` / `lvds_pll_enable()`, bridge ops `lvds_attach()` / `lvds_atomic_enable()` / `lvds_atomic_disable()`.
- Dependencies: DRM bridge/panel/connector/of helpers, Linux clk/reset/MMIO/polling, media bus formats, DT graph APIs.
- Integration role: separate platform driver for `"st,stm32mp25-lvds"`; exports a pixel clock via OF clock provider and participates in the DRM bridge chain behind the STM LTDC encoder.
- Risks: probe/link-mode logic around `drm_of_lvds_get_dual_link_pixel_order()` is subtle and DT-dependent; some register writes use helper macros inconsistently (`lvds_set(lvds, phy->ofs.PLLTESTCR, ...)` looks easy to misuse because other accesses add `phy->base`); mode determination relies on the connector mode list’s first entry.
- Study notes: single-link primary, single-link secondary, and dual-link are all represented explicitly. Pixel clock math is based on LVDS “7 bits per lane per pixel clock sample”, hence repeated `*7` / `/7` conversions.

## `sources/bpf-next/drivers/gpu/drm/sun4i/Kconfig`
- Purpose: Kconfig menu for Allwinner sun4i/sun6i/sun8i DRM components.
- Important symbols/config: umbrella `CONFIG_DRM_SUN4I` plus subdrivers `DRM_SUN4I_HDMI`, `DRM_SUN4I_HDMI_CEC`, `DRM_SUN4I_BACKEND`, `DRM_SUN6I_DSI`, `DRM_SUN8I_DW_HDMI`, `DRM_SUN8I_MIXER`, `DRM_SUN8I_TCON_TOP`.
- Dependencies: `DRM`, `COMMON_CLK`, `ARCH_SUNXI || COMPILE_TEST`; suboptions select helper frameworks like `DRM_MIPI_DSI`, `PHY_SUN6I_MIPI_DPHY`, `CEC_CORE`, `DRM_DW_HDMI`.
- Integration role: describes a modular display-engine family where the top-level DRM driver binds multiple components depending on SoC generation and enabled features.
- Risks: several subdrivers default to `DRM_SUN4I`, so enabling the top-level option implicitly expands build surface substantially.
- Study notes: the menu structure mirrors the component graph seen in source: backend/frontend/TCON core plus optional HDMI, DSI, DE2 mixer, and TCON TOP.

## `sources/bpf-next/drivers/gpu/drm/sun4i/Makefile`
- Purpose: object composition for the Allwinner DRM subsystem.
- Important symbols/config: grouped composite objects such as `sun4i-drm-y`, `sun4i-drm-hdmi-y`, `sun8i-mixer-y`, `sun4i-tcon-y`; conditional linkage based on Kconfig.
- Dependencies: Kconfig symbols from `sun4i/Kconfig`.
- Integration role: reveals subsystem layering: core DRM (`sun4i_drv.o`, `sun4i_framebuffer.o`), TCON driver bundle, optional backend/frontend, HDMI helpers, DE2 mixer, DSI, and TCON TOP.
- Risks: `sun4i-frontend.o` is only built when `CONFIG_DRM_SUN4I_BACKEND` is enabled, matching runtime assumptions in `sun4i_drv.c`; disabling backend removes frontend support entirely.
- Study notes: `sun4i-tv.o`, `sun6i_drc.o`, and other referenced objects are outside this prompt, so this file is the main visible map of missing adjacent components.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_backend.c`
- Purpose: Allwinner display backend engine implementation for layer composition, format setup, limited colorspace conversion, frontend interaction, and per-platform quirks.
- Important symbols: `struct sun4i_backend_quirks`, engine ops table `sun4i_backend_engine_ops`, layer update helpers (`*_coord`, `*_formats`, `*_buffer`, `*_zpos`), atomic policy in `sun4i_backend_atomic_check()`, component bind/unbind, and output-mux selection.
- Dependencies: component framework, DRM plane/atomic/DMA helpers, `sunxi_engine` abstraction, optional `sun4i_frontend`, regmap, reset/clk/of_graph.
- Integration role: one pipeline component under the sun4i DRM master. It registers itself in `drv->engine_list`, owns layer programming, and can route one plane through a frontend scaler/colorspace block when required.
- Risks: alpha/pipe assignment logic is hardware-specific and easy to regress; only one YUV plane and one frontend-fed layer are allowed. `sun4i_backend_find_frontend()` appears to `of_node_put(remote)` before comparing `remote == frontend->node`, which is worth careful lifetime review.
- Study notes: the engine composes in two pipes, not a full arbitrary blender, which explains the nontrivial `atomic_check()` constraints on alpha placement and z-order validity.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_backend.h`
- Purpose: backend register definitions, constants, state structure, and exported layer-programming helpers.
- Important symbols: register macros `SUN4I_BACKEND_*`, layer/format constants, `SUN4I_BACKEND_NUM_*` limits, `struct sun4i_backend`, and conversion helper `engine_to_sun4i_backend()`.
- Dependencies: clk/reset/regmap/of plus the local `sunxi_engine` abstraction and forward declaration of `sun4i_frontend`.
- Integration role: serves as the programming contract between backend core, layer code, and the CRTC/engine framework.
- Risks: many format and address macros encode hardware bit-level layout directly; callers must supply values already transformed into “bits” vs “bytes” where required.
- Study notes: header makes the hardware shape explicit: 4 layers, 1 frontend-fed layer max, 1 YUV plane max.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_crtc.c`
- Purpose: DRM CRTC glue between a `sunxi_engine` backend/frontend stack and the TCON timing controller.
- Important symbols: `struct sun4i_crtc` helper usage, `sun4i_crtc_atomic_*` callbacks, vblank enable/disable, `sun4i_crtc_mode_set_nofb()`, and constructor `sun4i_crtc_init()`.
- Dependencies: DRM atomic/vblank helpers, TCON interface (`sun4i_tcon_*`), `sunxi_engine` ops, OF graph for `crtc.port`.
- Integration role: created per TCON and associated engine; delegates mode programming to both TCON and engine, and bridges DRM event/vblank semantics to TCON interrupts.
- Risks: `sun4i_crtc_atomic_begin()` stores events in `scrtc->event`, but `atomic_flush()` also directly consumes `crtc->state->event`; that split is worth tracing with the rest of the pipeline. Encoder lookup assumes one encoder per TCON in practice.
- Study notes: overlay planes are created by the engine and then patched to point at this CRTC after `drm_crtc_init_with_planes()`.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_crtc.h`
- Purpose: small header defining the sun4i CRTC wrapper and init entry point.
- Important symbols: `struct sun4i_crtc`, `drm_crtc_to_sun4i_crtc()`, `sun4i_crtc_init()`.
- Dependencies: forward use of `sunxi_engine` and `sun4i_tcon`.
- Integration role: lets the wider driver treat the DRM CRTC plus engine/TCON linkage as one object.
- Risks: minimal; all behavior is in the `.c`.
- Study notes: only extra runtime state beyond `drm_crtc` is a cached pending vblank event pointer and backend/tcon references.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_drv.c`
- Purpose: top-level component-master DRM driver for Allwinner display pipelines, including pipeline discovery from DT graphs and DRM device lifecycle.
- Important symbols: `sun4i_drv_driver`, `sun4i_drv_bind()` / `sun4i_drv_unbind()`, BFS-like DT traversal helpers `sun4i_drv_traverse_endpoints()` / `sun4i_drv_add_endpoints()`, node classification predicates, and platform probe/remove/shutdown.
- Dependencies: DRM GEM DMA/fbdev/probe helpers, component framework, reserved memory, aperture removal, OF graph utilities, local frontend/TCON/TCON_TOP match tables.
- Integration role: root driver for `allwinner,*-display-engine` compatibles. It builds a component match list from pipeline phandles, binds all subcomponents, initializes framebuffer/mode_config/vblank, and registers the DRM device.
- Risks: pipeline discovery code is nontrivial and DT-dependent; comments explain why breadth-first order matters for correct encoder-to-CRTC matching. Disabled frontends are specially traversed but not added, so DT mistakes can create hard-to-debug partial pipelines.
- Study notes: dumb-buffer creation enforces even pitch for YUV compatibility. The driver deliberately caps DMA to 32-bit even where newer DE cores can do 40-bit.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_drv.h`
- Purpose: container for top-level driver private state.
- Important symbols: `struct sun4i_drv` with `engine_list`, `frontend_list`, and `tcon_list`.
- Dependencies: Linux list API.
- Integration role: attached to `drm->dev_private`; subcomponents register themselves into these lists during component bind.
- Risks: minimal, but list population order matters for helper lookups such as backend-to-frontend association.
- Study notes: this file shows the master driver’s private state is intentionally light; most hardware state lives in component-specific structs.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_framebuffer.c`
- Purpose: DRM mode_config/framebuffer helper initialization for the sun4i driver.
- Important symbols: `sun4i_de_atomic_check()`, `sun4i_de_mode_config_funcs`, `sun4i_de_mode_config_helpers`, `sun4i_framebuffer_init()`.
- Dependencies: DRM atomic helper check pipeline and GEM framebuffer creation.
- Integration role: installed by `sun4i_drv_bind()` after component binding; sets max dimensions, atomic check ordering, and uses runtime-PM-aware `drm_atomic_helper_commit_tail_rpm`.
- Risks: only helper-level logic here, but zpos normalization is explicitly part of atomic checking, so plane drivers depend on it.
- Study notes: max size is generous (`8192x8192`) compared with hardware-specific limits; actual acceptance is enforced deeper in plane/engine checks.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_framebuffer.h`
- Purpose: declaration for framebuffer/mode_config initialization.
- Important symbols: `sun4i_framebuffer_init(struct drm_device *drm)`.
- Dependencies: DRM device type in consumers.
- Integration role: single-function bridge between the master driver and mode_config setup code.
- Risks: none visible.
- Study notes: purely organizational header.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_frontend.c`
- Purpose: Allwinner display frontend/scaler/colorspace block implementation, used when backend alone cannot handle format conversion or scaling.
- Important symbols: scaler coefficient tables, exported BT.601 YUV->RGB coefficients `sunxi_bt601_yuv2rgb_coef`, runtime PM entry points `sun4i_frontend_init/exit`, format support and translation helpers, and update routines for buffer/format/coordinates.
- Dependencies: component framework, runtime PM, clk/reset/regmap, DRM framebuffer/DMA/format helpers, local driver state from `sun4i_drv.h`.
- Integration role: optional pipeline component registered in `drv->frontend_list`; backends can acquire it and use it for one layer requiring tiling/YUV/scaling conversion before feeding backend RGB formats.
- Risks: format support is tightly enumerated; unsupported sequences return `-EINVAL`. Runtime resume enables clocks and resets without checking clock API return values. Some behavior is implicitly tied to backend assumptions, such as only RGB output formats being supported.
- Study notes: tiled modifier handling is explicit and hardware-specific (`DRM_FORMAT_MOD_ALLWINNER_TILED`). Runtime PM is the power-control boundary; exported `sun4i_frontend_init()`/`exit()` are just PM get/put wrappers.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_frontend.h`
- Purpose: frontend register map, data structures, and exported helper declarations.
- Important symbols: `SUN4I_FRONTEND_*` register macros, tiled stride macro `SUN4I_FRONTEND_LINESTRD_TILED`, `struct sun4i_frontend_data`, `struct sun4i_frontend`, exported matcher `sun4i_frontend_of_table`, and update/init helpers.
- Dependencies: list/device/reset/clk/regmap and DRM plane types in consumers.
- Integration role: shared contract for frontend core users, especially backend code deciding whether to offload a plane to the frontend.
- Risks: input/output format macros encode hardware-specific semantic values; mismatches between format helper logic in `.c` and these constants would be silent register programming bugs.
- Study notes: header makes the feature boundary clear: frontend can manipulate format, tiling, CSC, and scaling before backend composition.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi.h`
- Purpose: hardware definitions and shared state for the sun4i/sun6i HDMI block, including DDC, TMDS, HPD, pad, PLL, and CEC register layout.
- Important symbols: extensive `SUN4I_HDMI_*` and `SUN6I_HDMI_*` register macros, `enum sun4i_hdmi_pkt_type`, `struct sun4i_hdmi_variant`, `struct sun4i_hdmi`, and factory declarations for DDC/TMDS/I2C helpers.
- Dependencies: DRM connector/encoder, regmap fields, Linux clocks/reset, CEC pin framework, I2C adapters.
- Integration role: common header for the HDMI implementation split across multiple files; variant struct abstracts substantial register-field differences between SoC generations.
- Risks: the DDC variant abstraction is dense and easy to misuse because field semantics differ subtly, including FIFO-threshold inclusivity and FIFO direction presence.
- Study notes: this header is effectively the HDMI block’s hardware specification in code form; DDC and TMDS clocks are modeled as clocks created by the driver rather than simple fixed parents.

## `sources/bpf-next/drivers/gpu/drm/sun4i/sun4i_hdmi_ddc_clk.c`
- Purpose: clock-provider implementation for the HDMI DDC bus clock divider.
- Important symbols: `struct sun4i_ddc`, divider search helper `sun4i_ddc_calc_divider()`, clock ops `sun4i_ddc_ops`, and creator `sun4i_ddc_create()`.
- Dependencies: common clock framework, regmap field API, HDMI variant data from `sun4i_hdmi.h`.
- Integration role: allocates a derived `hdmi-ddc` clock using variant-specific divider register placement and arithmetic; other HDMI code can then drive DDC transactions at the desired bus rate.
- Risks: best-rate search only considers rates `<= requested`; if the parent clock layout is poor, the chosen clock can undershoot noticeably. The algorithm depends on variant-provided `pre_div` and `m_offset` being correct.
- Study notes: divider programming packs `M` and `N` using the generic `SUN4I_HDMI_DDC_CLK_*` macros even though the field location is abstracted by a `regmap_field`, which keeps the arithmetic centralized while leaving bit placement to the variant.
