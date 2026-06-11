## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_regs.h`
- Purpose: register map and bitfield definitions for the R-Car DU display block, including core control, timing generation, planes, capture, palettes, sync, dual-output routing, and color conversion.
- Important symbols: `DSYSR`/`DSMR`/`DSSR` for display control/status, `DIER`/`DSRCR` for interrupt enable/clear, `DPPR` for plane priority packing, `DEFR*` feature-enable “magic code” registers, `Pn*` and `APn*` families for plane/alpha-plane programming, and Gen3/SoC-specific blocks like `DPLLCR`, `DIDSR`, `DEFR10`.
- Dependencies/configuration: relies on generic kernel bit macros such as `BIT()`, and encodes SoC-generation quirks in macro families rather than runtime logic.
- Integration role: this header is the ABI layer between the DU driver and MMIO hardware; companion `.c` files use these constants to assemble register values without hardcoded literals.
- Risks: many macros assume valid caller inputs (`n`, `p`, shift ranges); wrong generation/register pairing or missing unlock code fields (`*_CODE`) would silently program invalid state.
- Study notes: useful to group by subsystem rather than read top-to-bottom; several macros encode alternate meanings for the same bit positions depending on generation, so call sites matter.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_vsp.c`
- Purpose: integrates the DU with a Renesas VSP1 compositor, exposing VSP-backed DRM planes and driving atomic updates, framebuffer mapping, and vblank/page-flip completion.
- Important symbols: `rcar_du_vsp_complete()` handles VSP completion callbacks; `rcar_du_vsp_enable()/disable()` configure the LIF; `rcar_du_vsp_map_fb()/unmap_fb()` build/map SG tables for imported or contiguous DMA buffers; `rcar_du_vsp_plane_setup()` translates DRM plane state into `vsp1_du_atomic_config`.
- Dependencies/configuration: depends heavily on DRM atomic helpers, GEM DMA helpers, scatterlist/DMA APIs, V4L2 pixel formats via `rcar_du_format_info()`, and VSP1 DU APIs such as `vsp1_du_atomic_update()` and `vsp1_du_map_sg()`.
- Integration role: this is the compositor backend for the R-Car DU pipeline; it sits between DRM planes/CRTCs and the external VSP device, and also feeds writeback setup through `rcar_du_writeback_setup()`.
- Risks: SG-table lifetime is split across prepare/cleanup paths and writeback jobs, so failures must unwind exactly; format handling rewrites alpha-capable fourccs when blending disables per-pixel alpha, which is easy to miss in debugging.
- Study notes: Gen4 adds extra formats only through the format table; the plane state keeps mapped SG tables, so visible/non-visible transitions are important for resource ownership.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_vsp.h`
- Purpose: declares the DU/VSP integration types and public entry points, including per-plane wrapper state and optional stub implementations.
- Important symbols: `struct rcar_du_vsp`, `struct rcar_du_vsp_plane`, and `struct rcar_du_vsp_plane_state` with cached `format` and `sg_tables[3]`; conversion helpers `to_rcar_vsp_plane()` and `to_rcar_vsp_plane_state()`.
- Dependencies/configuration: gated by `CONFIG_DRM_RCAR_VSP`; disabled builds get inline `-ENXIO`/no-op stubs so callers can compile unconditionally.
- Integration role: shared contract between DU CRTC/writeback code and the VSP implementation file.
- Risks: plane state owns mapped SG tables but the header alone does not signal the prepare/cleanup discipline; misuse would leak DMA mappings.
- Study notes: the header is small, but the presence of SG tables in plane state is the key design choice to remember.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_writeback.c`
- Purpose: implements DRM writeback connector support for the R-Car DU by reusing VSP output memory mapping and queuing writeback jobs to the compositor.
- Important symbols: `struct rcar_du_wb_conn_state` caches validated format info; `struct rcar_du_wb_job` holds SG tables; `rcar_du_wb_prepare_job()/cleanup_job()` map/unmap framebuffer memory; `rcar_du_writeback_setup()` fills `vsp1_du_writeback_config` and queues the job.
- Dependencies/configuration: depends on DRM writeback core, connector/encoder atomic helper hooks, `rcar_du_vsp_map_fb()`, and `rcar_du_format_info()` for format validation.
- Integration role: bridges DRM writeback connector state to VSP writeback memory descriptors and completion signaling via `rcar_du_writeback_complete()`.
- Risks: only RGB formats are accepted; mode size must exactly match the CRTC mode, and writeback setup assumes `prepare_job` already installed `job->priv`.
- Study notes: the encoder helper `atomic_check` is the policy gate; actual job submission happens later from CRTC/VSP flush time.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_writeback.h`
- Purpose: exports writeback init/setup/completion hooks with Kconfig-controlled stubs.
- Important symbols: `rcar_du_writeback_init()`, `rcar_du_writeback_setup()`, `rcar_du_writeback_complete()`.
- Dependencies/configuration: enabled by `CONFIG_DRM_RCAR_WRITEBACK`; otherwise callers see inline no-ops or `-ENXIO`.
- Integration role: narrow interface from DU CRTC/VSP code into optional writeback support.
- Risks: the header forward-declares `struct vsp1_du_atomic_pipe_config` but the API actually uses `struct vsp1_du_writeback_config` in the implementation path, so readers should track the real call sites.
- Study notes: most semantics live in the `.c`; this file mainly preserves compile-time optionality.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_dw_hdmi.c`
- Purpose: thin platform wrapper for Synopsys DesignWare HDMI on R-Car Gen3, mainly supplying PHY tuning and a mode clock cap.
- Important symbols: `struct rcar_hdmi_phy_params` lookup table, `rcar_hdmi_mode_valid()` limiting pixel clock to 297 MHz, and `rcar_hdmi_phy_configure()` programming three PHY I2C registers.
- Dependencies/configuration: depends on the DW HDMI bridge core (`dw_hdmi_probe/remove`, `dw_hdmi_phy_i2c_write`) and DT compatible `renesas,rcar-gen3-hdmi`.
- Integration role: contributes SoC-specific PHY parameters to a generic DW HDMI driver instead of implementing a full custom encoder.
- Risks: PHY programming is purely table-driven with cutoff comparison; unsupported clocks return `-EINVAL`, and the 297 MHz cap is hardcoded from the table range.
- Study notes: most HDMI behavior is delegated to `dw_hdmi`; this file is mainly a glue layer.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_lvds.c`
- Purpose: full DRM bridge driver for R-Car LVDS encoders across multiple SoC generations, including PLL setup, mode selection, DT parsing, dual-link coordination, and runtime PM.
- Important symbols: `struct rcar_lvds_device_info` encodes generation/quirks/PLL handler; quirk bits such as `RCAR_LVDS_QUIRK_EXT_PLL` and `RCAR_LVDS_QUIRK_DUAL_LINK` drive large control-flow differences; `rcar_lvds_enable()/disable()` program sequencing; `rcar_lvds_pclk_enable()/disable()` expose extended-PLL control to the DU.
- Dependencies/configuration: uses DRM bridge/panel/of helpers, clocks, resets, runtime PM, `rcar_lvds_regs.h`, and DT bindings including optional `renesas,companion` for dual-link.
- Integration role: sits downstream of the DU encoder path and can also act as a clock provider-like component for DU dot-clock generation on D3/E3-class parts.
- Risks: enable/disable ordering is hardware-sensitive, especially for Gen3 quirks and dual-link companion recursion; DT companion handling mutates another bridge’s private state, explicitly called out as a FIXME.
- Study notes: read this in three layers: PLL math, bridge enable/disable sequencing, then DT/SoC quirk resolution; the D3/E3 PLL search code is the most algorithmic part.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_lvds.h`
- Purpose: public API for DU code to control LVDS extended PLLs and query link topology.
- Important symbols: `rcar_lvds_pclk_enable()`, `rcar_lvds_pclk_disable()`, `rcar_lvds_dual_link()`, `rcar_lvds_is_connected()`.
- Dependencies/configuration: active only when `CONFIG_DRM_RCAR_LVDS` is enabled; otherwise returns `-ENOSYS` or `false`.
- Integration role: lets the DU driver treat LVDS mostly as a bridge, but still call special clock-control hooks for SoCs where LVDS generates DU clocks.
- Risks: callers must understand that `pclk_disable()` can also keep the encoder enabled in some extended-PLL cases; the stub API makes absence of support explicit.
- Study notes: this header is intentionally narrow; topology queries are as important as clock hooks.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_lvds_regs.h`
- Purpose: register definitions for the R-Car LVDS block, spanning Gen2/Gen3 and D3/E3-only extended PLL and stripe logic.
- Important symbols: `LVDCR0/1` for mode/power/channel control, `LVDPLLCR` with several generation-specific field interpretations, `LVDCTRCR` and `LVDCHCR` for signal/lane routing, and D3/E3-only `LVDSTRIPE`, `LVDSCR`, `LVDDIV`.
- Dependencies/configuration: assumes users know which fields apply to which generation; many bit names are overloaded (`PWD` vs `BEN`).
- Integration role: low-level MMIO vocabulary consumed by `rcar_lvds.c`.
- Risks: same register offsets expose incompatible semantics across variants; using the wrong field set is an easy bring-up failure mode.
- Study notes: separate “simple PLL” versus “extended PLL” mentally; the comments already mark the variant boundaries.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_mipi_dsi.c`
- Purpose: DRM bridge plus MIPI DSI host driver for R-Car DSI TX blocks, handling PLL/PHY programming, video-mode startup, HS clocking, and short command transfers.
- Important symbols: `struct rcar_mipi_dsi_device_info` parameterizes V3U vs V4H hardware; `rcar_mipi_dsi_parameters_calc()` and `rcar_mipi_dsi_pll_calc()` derive PLL settings; `rcar_mipi_dsi_startup()` sequences PHY/PLL/video clocks; host ops implement register-based command TX/RX limited to 16-byte payloads.
- Dependencies/configuration: depends on DRM bridge and MIPI DSI host frameworks, DSI register macros, clock/reset APIs, `read_poll_timeout`, and downstream bridges/panels discovered from DT.
- Integration role: combines link bring-up for video streaming with command-mode transactions needed by attached DSI peripherals.
- Risks: command mode is deliberately limited to 16-byte payloads and uses polling only; PLL search may leave `setup_info` underpopulated if no valid config exists, and several error paths only log generic failures.
- Study notes: the file splits cleanly into PHY test-write tables, PLL math, video startup/shutdown, then DSI host command transport; V3U/V4H differences are mostly data-driven.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_mipi_dsi.h`
- Purpose: exports DU-facing hooks to enable/disable the DSI pixel clock path around atomic bridge sequencing.
- Important symbols: `rcar_mipi_dsi_pclk_enable()` and `rcar_mipi_dsi_pclk_disable()`.
- Dependencies/configuration: controlled by `CONFIG_DRM_RCAR_MIPI_DSI`; disabled builds provide empty inline stubs.
- Integration role: allows the DU side to coordinate DSI startup before video transmission.
- Risks: no return value on disable, and the enable stub silently does nothing when support is absent.
- Study notes: this is a bridge-control shim, not a full public host API.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_mipi_dsi_regs.h`
- Purpose: exhaustive register/bitfield definitions for the R-Car DSI transmitter: command, RX, video, PPI, clock, PLL, and PHY test interfaces.
- Important symbols: `TXCM*` and `RXP*` for command path, `TXVM*` for video-mode packetization/timings, `PPI*`/`PPICL*` for lane/clock control, `CLOCKSET*`/`VCLKSET`/`PHYSETUP` for PLL and video clocking, and `PHTW/PHTR/PHTC` for PHY test writes.
- Dependencies/configuration: uses `BIT_U32`, `GENMASK_U32`, and `FIELD_PREP`; semantics match code in `rcar_mipi_dsi.c`.
- Integration role: hardware ABI for both bridge/video startup and command-mode transport.
- Risks: many fields are tightly coupled to hardware sequencing; incorrect mask/value composition can look syntactically fine but wedge the PHY or link state machines.
- Study notes: the register blocks map closely onto the implementation phases in the `.c` file, which makes cross-reading effective.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/Kconfig`
- Purpose: Kconfig entry points for the RZ/G2L DU DRM driver and its optional embedded MIPI DSI encoder support.
- Important symbols: `DRM_RZG2L_DU` selects DMA GEM/KMS helper infrastructure and depends on `VIDEO_RENESAS_VSP1`; `DRM_RZG2L_USE_MIPI_DSI` and `DRM_RZG2L_MIPI_DSI` split user-visible enablement from tristate build logic.
- Dependencies/configuration: build requires DRM, OF, and VSP1; MIPI DSI additionally depends on `DRM_BRIDGE` and selects `DRM_MIPI_DSI`.
- Integration role: defines the feature matrix that the `rz-du` sources assume.
- Risks: `def_tristate DRM_RZG2L_DU` couples DSI module state to the main DU driver, so build expectations should follow that linkage.
- Study notes: the Kconfig confirms that VSP1 is not optional for the core DU path here.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/Makefile`
- Purpose: object composition for the RZ/G2L DRM driver and standalone MIPI DSI module.
- Important symbols: `rzg2l-du-drm-y` core objects, conditional `rzg2l_du_vsp.o` inclusion under `CONFIG_VIDEO_RENESAS_VSP1`, and `obj-$(CONFIG_DRM_RZG2L_MIPI_DSI) += rzg2l_mipi_dsi.o`.
- Dependencies/configuration: mirrors the Kconfig split between DU core and MIPI DSI support.
- Integration role: shows that the DU core and the MIPI DSI bridge are separate modules, while VSP support is compiled into the DU module.
- Risks: none in code logic, but the object layout matters when tracing symbol ownership across modules.
- Study notes: useful quick map for which files participate in the main `rzg2l-du-drm` module.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_crtc.c`
- Purpose: implements the single RZ/G2L DU CRTC, including timing register programming, start/stop sequencing, page-flip completion, vblank control, and VSP-driven atomic flush.
- Important symbols: `rzg2l_du_crtc_set_display_timing()` programs `DU_DITR*`/`DU_PBCR0`; `rzg2l_du_crtc_get()/put()` manage clocks and reset; `rzg2l_du_crtc_atomic_*` hooks integrate event handling and VSP flush.
- Dependencies/configuration: depends on device clocks (`aclk`, `pclk`, `vclk`), reset control, DRM atomic/vblank helpers, and `rzg2l_du_vsp_*`.
- Integration role: central display pipe control for the RZ/G2L driver; it owns hardware enablement while the VSP owns plane composition.
- Risks: `clk_prepare_enable(rcrtc->rzg2l_clocks.dclk)` inside timing setup has no error handling and may be called repeatedly; page-flip timeout fallback forcibly completes events after 50 ms.
- Study notes: this file is intentionally simple because composition and memory handling are delegated to VSP; the only CRTC state extension currently visible is `outputs`.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_crtc.h`
- Purpose: declares the RZ/G2L CRTC object/state and public helpers.
- Important symbols: `struct rzg2l_du_crtc` with `initialized`, vblank/page-flip fields, VSP attachment, optional source metadata, reset, and three clocks; `struct rzg2l_du_crtc_state` with `outputs`.
- Dependencies/configuration: includes DRM CRTC/writeback headers and VSP1 API types; the struct stores a `vsp_pipe` index for compositor routing.
- Integration role: shared internal contract across driver, KMS, and VSP code.
- Risks: `sources`/`sources_count` are declared here but not used in the visible subset, so their lifecycle is elsewhere.
- Study notes: the design is single-CRTC today (`RZG2L_DU_MAX_CRTCS` in the driver header), but the struct is prepared for routing metadata.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_drv.c`
- Purpose: top-level DRM platform driver for RZ/G2L DU, providing SoC match data, probe/remove/shutdown, DMA mask setup, modeset init, and DRM device registration.
- Important symbols: three `rzg2l_du_device_info` instances describe channel masks and output routing; `rzg2l_du_probe()` allocates `struct rzg2l_du_device`, maps MMIO, initializes KMS, and registers the DRM device.
- Dependencies/configuration: uses `devm_drm_dev_alloc`, GEM DMA helpers, fbdev DMA helpers, DT match data, and `rzg2l_du_modeset_init()`.
- Integration role: root object owner for the RZ/G2L DU subsystem and source of per-SoC routing policy.
- Risks: output routing is static and minimal; failures after KMS init rely on `drm_kms_helper_poll_fini()` cleanup without more granular rollback in this file.
- Study notes: the SoC tables are the best place to see which outputs each supported variant exposes.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_drv.h`
- Purpose: internal driver-wide declarations for RZ/G2L DU device topology and routing metadata.
- Important symbols: `enum rzg2l_du_output`, `struct rzg2l_du_output_routing`, `struct rzg2l_du_device_info`, and `struct rzg2l_du_device` with embedded DRM device, single CRTC array, and VSP array.
- Dependencies/configuration: ties together CRTC and VSP headers; hardcodes maximum counts (`1` CRTC, `1` VSP, `1` DSI) for the visible driver scope.
- Integration role: common state shared by probe, KMS, encoder, CRTC, and VSP code.
- Risks: fixed maxima mirror current SoC support; expanding hardware support would require structural changes, not just new match data.
- Study notes: routing uses “possible outputs” as a bitmask of CRTCs, not named endpoints.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_encoder.c`
- Purpose: creates DRM encoders for DU outputs and attaches either a panel bridge or an external bridge found from device tree.
- Important symbols: `rzg2l_du_encoder_count_ports()` distinguishes single-port panel DTs, `rzg2l_du_encoder_mode_valid()` caps `DPAD0` at 83.5 MHz, and `rzg2l_du_encoder_init()` allocates the encoder, attaches the bridge, and creates a bridge connector.
- Dependencies/configuration: relies on DRM bridge/panel/of helpers and output routing from `rzg2l_du_drv.h`.
- Integration role: converts DT-described downstream entities into DRM encoder/connector chains anchored on the DU.
- Risks: DPAD panel detection is heuristic (`count_ports == 1`); non-panel one-port topologies would be misclassified in this logic.
- Study notes: connector creation is bridge-centric; there is no custom connector implementation here.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_encoder.h`
- Purpose: declares the thin RZ/G2L encoder wrapper and init helper.
- Important symbols: `struct rzg2l_du_encoder` adds only the `output` enum to a `drm_encoder`; `to_rzg2l_encoder()` converts back.
- Dependencies/configuration: coupled to output routing enum from the driver header.
- Integration role: small type wrapper used mainly to recover output type during mode validation and routing setup.
- Risks: none beyond standard wrapper usage.
- Study notes: the minimal wrapper reflects that most encoder behavior is delegated to downstream bridges.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_kms.c`
- Purpose: sets up RZ/G2L DRM mode configuration, framebuffer validation, format lookup, VSP discovery from DT, encoder creation, and final CRTC/encoder routing.
- Important symbols: `rzg2l_du_format_infos[]` maps DRM fourcc to V4L2/VSP-friendly metadata; `rzg2l_du_fb_create()` enforces supported formats and max pitch; `rzg2l_du_vsps_init()` parses `renesas,vsps`; `rzg2l_du_modeset_init()` assembles the display pipeline.
- Dependencies/configuration: depends on DRM mode config/gem framebuffer helpers, DT graph parsing, VSP1 topology from the `renesas,vsps` property, and encoder/VSP helpers.
- Integration role: this is the assembly layer that ties SoC routing info, VSP instances, CRTCs, and downstream encoders into a usable DRM device.
- Risks: `cells = ret / rcdu->num_crtcs - 1` assumes a very specific `renesas,vsps` property layout; malformed DT input quickly becomes `-EINVAL`.
- Study notes: format metadata here is shared with the VSP code and is the authoritative format policy for the RZ/G2L DU subset.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_kms.h`
- Purpose: publishes RZ/G2L format metadata and KMS entry points.
- Important symbols: `struct rzg2l_du_format_info` with `fourcc`, V4L2 format, plane count, and horizontal subsampling; `rzg2l_du_format_info()`, `rzg2l_du_modeset_init()`, `rzg2l_du_dumb_create()`.
- Dependencies/configuration: forward-declares GEM and DMA-buf types for framebuffer/import-related helpers.
- Integration role: glue header between KMS, VSP, and driver code.
- Risks: declares `rzg2l_du_gem_prime_import_sg_table()` but no implementation is visible in this subset.
- Study notes: the format struct is intentionally small because RZ/G2L relies on VSP for most pixel handling.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_vsp.c`
- Purpose: VSP-backed compositor implementation for RZ/G2L, exposing DRM planes, formatting plane state into VSP atomic updates, and reporting completion/vblank to the CRTC.
- Important symbols: `rzg2l_du_vsp_complete()`, `rzg2l_du_vsp_enable()/disable()`, `rzg2l_du_vsp_get_drm_plane()`, `__rzg2l_du_vsp_plane_atomic_check()`, and `rzg2l_du_vsp_plane_setup()`.
- Dependencies/configuration: uses DRM plane helpers, GEM DMA objects, VSP1 DU APIs, and format metadata from `rzg2l_du_kms.c`.
- Integration role: analogous to the R-Car VSP path but simpler: it uses direct DMA addresses from GEM DMA objects and does not manage imported SG mappings or writeback.
- Risks: plane removal path derives the VSP pipe from `old_state->crtc`; incorrect state transitions could misroute disable calls if old state were inconsistent.
- Study notes: only two planes are allocated here, with primary/overlay type decided by number of CRTCs; the implementation assumes VSP1-backed DMA-contiguous buffers.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_du_vsp.h`
- Purpose: declares RZ/G2L VSP compositor objects, plane state, and optional stub APIs.
- Important symbols: `struct rzg2l_du_vsp_plane`, `struct rzg2l_du_vsp`, `struct rzg2l_du_vsp_plane_state`, plus `rzg2l_du_vsp_get_drm_plane()`.
- Dependencies/configuration: enabled when `CONFIG_VIDEO_RENESAS_VSP1` is set; otherwise returns `-ENXIO` or no-ops.
- Integration role: shared interface between the KMS/CRTC side and the VSP implementation.
- Risks: unlike the R-Car variant, this state stores only `format`; it assumes memory access via GEM DMA objects and thus has stricter implicit buffer expectations.
- Study notes: compare with `rcar_du_vsp.h` to see what features were intentionally dropped for the RZ/G2L path.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_mipi_dsi.c`
- Purpose: MIPI DSI host and DRM bridge driver for RZ/G2L/RZ/V2H-family hardware, including two distinct PHY/clocking implementations, runtime PM, video-mode streaming, and memory-backed DCS packet transport.
- Important symbols: `struct rzg2l_mipi_dsi_hw_info` abstracts hardware families; `rzg2l_mipi_dsi_dphy_init()` handles the simpler PHY, while `rzv2h_mipi_dsi_dphy_init()` and related timing-table helpers support RZ/V2H; `rzg2l_mipi_dsi_host_transfer()` builds descriptor-based TX/RX operations using a coherent external buffer.
- Dependencies/configuration: depends on DRM bridge/MIPI DSI host frameworks, runtime PM, reset/clock APIs, DMA coherent memory, Renesas clock namespace helpers (`rzg2l_cpg_dsi_div_set_divider`, `rzv2h_get_pll_*`), and DT downstream bridge discovery.
- Integration role: unlike the older R-Car DSI driver, this one owns both bridge sequencing and a richer command transport path, and reports a required clock-divider ratio back to the Renesas CPG.
- Risks: hardware behavior is highly timing-sensitive; probe temporarily initializes the PHY with a fake 80 Mbps timing just to read `TXSETR`, and descriptor-based packet transport assumes the coherent DCS buffer is always available and large enough.
- Study notes: mentally split the file into common bridge/host flow and two PHY backends; the RZ/V2H path is much more table- and PLL-driven than the base RZ/G2L path.

## `sources/bpf-next/drivers/gpu/drm/renesas/rz-du/rzg2l_mipi_dsi_regs.h`
- Purpose: register map for the RZ/G2L/RZ/V2H MIPI DSI controller, covering PHY, PLL, link, video channel, and sequence-descriptor command engine registers.
- Important symbols: PHY control/timing registers (`DSIDPHYCTRL0`, `DSIDPHYTIM*`), RZ/V2H PLL/timing registers (`PLLENR`, `PLLCLKSET*`, `PHYT*`), video channel registers (`VICH1*`), and descriptor engine registers (`SQCH0DSC0*`, `RXRSS0R`).
- Dependencies/configuration: macros rely on generic `BIT`/`GENMASK`; several fields are family-specific but share one header through per-device register offsets.
- Integration role: low-level programming interface for both PHY bring-up and descriptor-based DSI command/video operations in `rzg2l_mipi_dsi.c`.
- Risks: a single header spans two hardware register layouts, so correct use depends on `phy_reg_offset` and `link_reg_offset` from match data.
- Study notes: sequence-channel descriptor registers are the distinctive part versus the older R-Car DSI block.

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/Kconfig`
- Purpose: enables the legacy SH Mobile DRM driver.
- Important symbols: `DRM_SHMOBILE` selects backlight, GEM DMA, KMS/display helpers, bridge connector support, and videomode helpers.
- Dependencies/configuration: depends on DRM, PM, and Renesas/SH Mobile architectures or `COMPILE_TEST`.
- Integration role: build gate for the `shmob-drm` module.
- Risks: none in code, but the legacy driver still depends on platform data in some paths as seen in the sources.
- Study notes: helper selections show this driver predates some newer DRM patterns but has been ported to atomic helpers.

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/Makefile`
- Purpose: defines the object list for the `shmob-drm` module.
- Important symbols: `shmob-drm-y` includes CRTC, driver, KMS, and plane objects.
- Dependencies/configuration: tied directly to `CONFIG_DRM_SHMOBILE`.
- Integration role: quick module composition map for the legacy SH Mobile DRM stack.
- Risks: none.
- Study notes: the absence of separate bridge/encoder objects reflects the simpler legacy architecture.

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_crtc.c`
- Purpose: implements the SH Mobile LCDC CRTC, encoder, and connector logic, including hardware timing setup, page-flip/vblank handling, legacy panel bridge fallback, and bus-format-to-register translation.
- Important symbols: `shmob_drm_crtc_setup_geometry()` maps connector bus format and mode timing into LCDC registers; `shmob_drm_crtc_atomic_enable()/disable()` sequence runtime PM, reset, dot clock, geometry, and output enable; `shmob_drm_encoder_create()` and `shmob_drm_connector_create()` support both modern bridge and legacy platform-data modes.
- Dependencies/configuration: depends on LCDC register helpers from `shmob_drm_regs.h`, DRM atomic helpers, runtime PM, panel/bridge/of helpers, and optional platform data with `videomode`.
- Integration role: much of the display stack lives here, not just the CRTC, because the driver supports both DT/bridge and legacy pdata connector paths.
- Risks: hardware waits are busy loops or fixed 50 ms page-flip timeouts; the legacy `page_flip` path bypasses full atomic commit flow and directly swaps the primary plane FB state.
- Study notes: this file mixes modern DRM atomic hooks with substantial legacy support; separating “CRTC core” from “legacy encoder/connector” while reading helps.

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_crtc.h`
- Purpose: declares SH Mobile CRTC and legacy connector wrapper types plus creation helpers.
- Important symbols: `struct shmob_drm_crtc` stores the pending vblank event and waitqueue; `struct shmob_drm_connector` wraps a connector with its encoder and fixed `videomode`.
- Dependencies/configuration: shared between the driver, KMS, and plane code.
- Integration role: exposes the minimal private state needed by IRQ and modeset logic.
- Risks: connector wrapper exists only for the legacy pdata path, so readers must not assume it is always present.
- Study notes: the private CRTC state is deliberately tiny because most hardware state is kept in the parent device.

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_drv.c`
- Purpose: top-level SH Mobile DRM platform driver with clock selection, IRQ handling, runtime/system PM, DRM device allocation, and KMS registration.
- Important symbols: `shmob_drm_setup_clocks()` maps logical clock sources to clock names and `LDDCKR` source bits; `shmob_drm_irq()` acknowledges LCDC interrupts and completes vblank/page flips; `shmob_drm_probe()` supports both DT match data and legacy platform data.
- Dependencies/configuration: uses GEM DMA/fbdev DMA helpers, runtime PM, LCDC register helpers, platform IRQs, and `shmob_drm_modeset_init()`.
- Integration role: root owner of the SH Mobile display device and the place where legacy platform data and DT configuration converge.
- Risks: interrupt enable and status bits share `LDINTR`, forcing spinlock-protected read-modify-write logic that is easy to break; the driver still has dual configuration paths, increasing maintenance surface.
- Study notes: probe flow is conventional, but clock-source handling explains later register programming in the CRTC code.

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_drv.h`
- Purpose: internal SH Mobile driver state and configuration declarations.
- Important symbols: `struct shmob_drm_config` stores clock source/divider; `struct shmob_drm_device` holds MMIO, selected dot clock, interrupt state, embedded DRM device, and single CRTC/encoder/connector instances.
- Dependencies/configuration: includes platform data type `struct shmob_drm_platform_data`, reflecting legacy non-DT support.
- Integration role: central shared state for IRQ, CRTC, KMS, and probe code.
- Risks: only one CRTC/encoder/connector is modeled here, matching hardware assumptions in the visible code.
- Study notes: `lddckr` is precomputed in probe and reused later during CRTC enable.

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_kms.c`
- Purpose: SH Mobile mode-setting assembly and framebuffer policy, including format metadata, framebuffer validation, and creation of CRTC/encoder/connector objects.
- Important symbols: `shmob_drm_format_infos[]` maps fourccs to LCDC register encodings and byte-swap rules; `shmob_drm_fb_create()` validates pitch/alignment and YUV chroma pitch relationships; `shmob_drm_modeset_init()` wires together the display objects and mode config.
- Dependencies/configuration: depends on DRM mode config and GEM framebuffer helpers plus register definitions from `shmob_drm_regs.h`.
- Integration role: provides the format-policy layer and initializes the single-pipeline KMS topology.
- Risks: YUV validation is narrowly tailored to the listed packed/semi-planar formats; unsupported formats fail at FB creation time rather than later plane checks.
- Study notes: format entries carry hardware register values directly, so this table is the fastest way to understand supported pixel layouts.

## `sources/bpf-next/drivers/gpu/drm/renesas/shmobile/shmob_drm_kms.h`
- Purpose: publishes SH Mobile format metadata and KMS init entry point.
- Important symbols: `struct shmob_drm_format_info` with `lddfr`, `ldbbsifr`, `ldddsr`, and `bpp`; helper macro `shmob_drm_format_is_yuv()`.
- Dependencies/configuration: couples high-level fourcc handling to LCDC-specific register encodings.
- Integration role: shared format contract between framebuffer validation and plane programming code.
- Risks: the compact struct hides significant hardware semantics in opaque register fragments, so misuse requires cross-reading with call sites and register definitions.
- Study notes: `lddfr` being the YUV discriminator is the key shortcut when tracing format-dependent behavior.
