## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-dtg.c`
- Purpose: programs the DCSS timing generator (DTG): display timing windows, per-channel placement, alpha/blending policy, and line-based IRQs used for vblank plus context-loader kicks.
- Important symbols/config: `struct dcss_dtg`; control bits in `DCSS_DTG_TC_CONTROL_STATUS` (`DTG_START`, `CH{1,2,3}_EN`, `CH1_ALPHA_SEL`, `DEFAULT_FG_ALPHA_*`); line IRQ bits `LINE0_IRQ`/`LINE1_IRQ`; `dcss_dtg_sync_set()` derives DTG/display rectangles from `struct videomode`.
- Dependencies: relies on `dcss_ctxld_*` for deferred register programming, `dcss_writel/readl/update` MMIO helpers, `clk_*` for pixel clock changes, and DRM plane alpha/format info from higher layers.
- Integration role: plane code calls `dcss_dtg_plane_pos_set()`, `dcss_dtg_plane_alpha_set()`, and `dcss_dtg_ch_enable()`; CRTC/display bring-up uses `dcss_dtg_sync_set()`, `dcss_dtg_enable()`, and IRQ toggles.
- Risks: `dcss_dtg_plane_pos_set()` uses `p_lrc_x = p_ulc_x + pw` and `p_lrc_y = p_ulc_y + ph` without obvious `-1`, so correctness depends on hardware coordinate conventions; `dcss_dtg_write()` writes directly only before `in_use`, then depends on ctxld ordering; IRQ enable state is tracked manually in `ctxld_kick_irq_en`.
- Study note: read this with the ctxld implementation and the DCSS CRTC path, because the key behavior is not raw MMIO but “write-through + queued context load” sequencing.

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-kms.c`
- Purpose: top-level DRM/KMS device setup for the i.MX8MQ DCSS path.
- Important symbols/config: `dcss_kms_driver`, `dcss_drm_mode_config_funcs`, `dcss_mode_config_helpers`; `dcss_kms_bridge_connector_init()` creates one encoder plus a bridge-backed connector.
- Dependencies: DRM GEM DMA helpers, fbdev DMA helpers, bridge/connector discovery via `drm_of_find_panel_or_bridge()`, and DCSS-specific `dcss_crtc_init()/deinit()`.
- Integration role: `dcss_kms_attach()` allocates the DRM device, initializes mode config/vblank/bridge/CRTC, registers the device, and starts the generic DRM client; `detach` and `shutdown` unwind or quiesce atomic state.
- Risks: no panel-only fallback if `drm_of_find_panel_or_bridge()` returns only a panel and no bridge; cleanup paths are explicit and must stay aligned with future init changes.
- Study note: this file is orchestration only; actual modeset/plane semantics live in the DCSS CRTC/plane helpers.

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-kms.h`
- Purpose: local type declarations for the DCSS DRM objects.
- Important symbols/config: `struct dcss_plane` adds `ch_num`; `struct dcss_crtc` tracks three planes, IRQ number, and `disable_ctxld_kick_irq`; `struct dcss_kms_dev` embeds `drm_device`, CRTC, encoder, connector.
- Dependencies: DRM core types and opaque DCSS-specific init functions.
- Integration role: shared contract between `dcss-kms.c`, plane code, and the unseen CRTC implementation.
- Risks: header exposes internal layout assumptions such as exactly three planes/channels.
- Study note: `ch_num` is the link between DRM plane z-order and DCSS hardware channel programming.

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-plane.c`
- Purpose: implements DCSS DRM plane validation and programming, including format/modifier checks, rotation limits, scaler setup, DPR base addresses, DTG placement, and channel enable/disable.
- Important symbols/config: `dcss_common_formats`; primary-vs-overlay modifier tables; `dcss_plane_atomic_check()` enforces size/rotation/cropping/modifier rules; `dcss_plane_atomic_update()` programs DPR, scaler, DTG, and alpha.
- Dependencies: DRM atomic helpers, framebuffer DMA helpers, `dcss_dpr_*`, `dcss_scaler_*`, and `dcss_dtg_*`.
- Integration role: this is the per-plane hardware programming layer for DCSS. It translates DRM plane state into memory layout, scaler configuration, rotation, destination position, and DTG channel state.
- Risks: base-address math is format-specific and easy to break for packed YUV; `dcss_plane_needs_setup()` assumes both old/new framebuffers exist before dereferencing format/modifier; overlay planes intentionally force linear-only scanout even when modifiers are present.
- Study note: follow the update order carefully: DPR format/resolution/rotation, address programming, scaler setup, DTG placement/alpha, then channel enables.

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-scaler.c`
- Purpose: programs the DCSS scaler blocks for three channels, including coefficient generation, format/resolution setup, chroma positioning, and late writeout of enable bits from IRQ context.
- Important symbols/config: `struct dcss_scaler_ch`; fixed-point filter machinery (`mult_q`, `div_q`, `exp_approx_q`); Gaussian and nearest-neighbor coefficient generation; `dcss_scaler_setup()` is the main public entrypoint.
- Dependencies: DRM format metadata, ctxld write interface, and DCSS channel ownership from plane code.
- Integration role: plane updates call `dcss_scaler_set_filter()`, `dcss_scaler_setup()`, and `dcss_scaler_ch_enable()`; `dcss_scaler_write_sclctrl()` is deferred/IRQ-safe control-register emission.
- Risks: coefficient programming is highly hardware-packed and phase-sensitive; incorrect chroma location or dimension handling would produce subtle color/phase artifacts; `dcss_scaler_ch_enable()` only marks control dirty, so correct later `write_sclctrl()` execution is required.
- Study note: treat this as two layers: math/filter design and register packing. Most bugs will come from their boundary, not the Gaussian math alone.

## `sources/bpf-next/drivers/gpu/drm/imx/dcss/dcss-ss.c`
- Purpose: configures the DCSS subsampler/sync stage (`SS`), mostly display timing and optional subsampling coefficients.
- Important symbols/config: `struct dcss_ss`; `dcss_ss_subsam_set()` writes fixed coefficients/clipping; `dcss_ss_sync_set()` converts `videomode` into display/HSYNC/VSYNC/DE windows; `RUN_EN` starts the block.
- Dependencies: ctxld/MMIO helpers and `struct videomode`.
- Integration role: companion timing block to DTG in DCSS bring-up, using the same queued-write pattern as other DCSS units.
- Risks: fixed “magic” coefficient values in `dcss_ss_subsam_set()` are unexplained here; `dcss_ss_write()` mirrors the DTG behavior where active hardware updates depend on ctxld application order.
- Study note: compare its timing math with `dcss_dtg_sync_set()` to understand how SS and DTG divide responsibility.

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/Kconfig`
- Purpose: Kconfig entry points for the legacy i.MX DRM/IPUv3 stack and optional output blocks.
- Important symbols/config: `DRM_IMX` selects KMS/GEM DMA/videomode helpers and depends on `IMX_IPUV3_CORE`; optional outputs are `DRM_IMX_PARALLEL_DISPLAY`, `DRM_IMX_TVE`, `DRM_IMX_LDB`, and `DRM_IMX_HDMI`.
- Dependencies: DRM core, i.MX architecture/test builds, bridge/panel helper subsystems, and specific clock/regmap requirements for TVE/LDB/HDMI.
- Integration role: determines which platform drivers and bridge components build into the IPUv3 display subsystem.
- Risks: feature dependency mix is nontrivial; enabling outputs without understanding component/OF topology can still lead to probe deferrals or missing bridges.
- Study note: this stack is component-based; Kconfig controls available participants, not a monolithic driver.

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/Makefile`
- Purpose: build wiring for the IPUv3 DRM subsystem.
- Important symbols/config: `imxdrm-objs := imx-drm-core.o ipuv3-crtc.o ipuv3-plane.o`; optional objects map directly to Kconfig symbols.
- Dependencies: Kbuild object aggregation.
- Integration role: shows the core driver split between master (`imx-drm-core`) and per-CRTC/plane support, with output blocks as separate modules/objects.
- Risks: none in logic; useful mainly to confirm composition boundaries.
- Study note: the absence of bridge code in `imxdrm-objs` reinforces that output drivers are separate component participants.

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/dw_hdmi-imx.c`
- Purpose: i.MX6-specific wrapper around Synopsys DW-HDMI, adding SoC PHY/MPLL tables, mode validation, and DRM component binding.
- Important symbols/config: `imx_mpll_cfg`, `imx_cur_ctr`, `imx_phy_config`; `dw_hdmi_imx_encoder_enable()` selects the HDMI mux via `IOMUXC_GPR3`; `dw_hdmi_imx_atomic_check()` populates `imx_crtc_state`.
- Dependencies: DW-HDMI bridge core, syscon/regmap for IOMUXC GPR, DRM component framework, and `imx_drm_encoder_parse_of()`.
- Integration role: probe creates the DW-HDMI core instance and finds the downstream bridge; component bind later adds the encoder and attaches the bridge into the master DRM device.
- Risks: supported clock range is capped at 216 MHz even though comments note higher hardware capability; bind/probe split means lifetime/order bugs would show up as component failures.
- Study note: this file mostly adapts generic DW-HDMI to i.MX routing and timing metadata rather than implementing modeset itself.

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/imx-drm-core.c`
- Purpose: component master and DRM device core for the IPUv3-based i.MX display subsystem.
- Important symbols/config: custom `imx_drm_atomic_check()` reruns modeset checks and assigns PRE/PRG channels via `ipu_planes_assign_pre()`; `imx_drm_atomic_commit_tail()` waits for flip completion and handles deferred plane disable.
- Dependencies: DRM atomic core/helpers, component framework, OF component matching, GEM DMA/fbdev helpers, and IPUv3 plane/CRTC code.
- Integration role: owns DRM device creation/registration, mode config/vblank setup, component bind/unbind, and dumb-buffer alignment policy.
- Risks: `compare_of()` contains special cases for CRTC and LDB matching; deferred plane-disable logic depends on `ipu_plane_disable_deferred()` after flip-done wait; `legacyfb_depth` is user-tunable and lightly validated.
- Study note: this is the policy center for the IPUv3 stack; read it before the per-block files to understand why later helpers force modesets or defer disable.

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/imx-drm.h`
- Purpose: shared private DRM state and exported helper declarations for the IPUv3 i.MX stack.
- Important symbols/config: `struct imx_crtc_state` extends `drm_crtc_state` with `bus_format`, `bus_flags`, and DI pin selection; exports `imx_drm_encoder_parse_of()` and `ipu_planes_assign_pre()`.
- Dependencies: DRM core types and external `ipu_drm_driver`.
- Integration role: common contract between output encoders/bridges and the IPUv3 CRTC.
- Risks: output drivers must populate `imx_crtc_state` consistently or DI setup will be wrong.
- Study note: this header explains how bridge/encoder code communicates bus format and sync pin routing into the CRTC.

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/imx-ldb.c`
- Purpose: LVDS display bridge driver for i.MX53/i.MX6, including split-mode handling, bus-format interpretation, clock routing, and encoder/bridge attachment.
- Important symbols/config: `ldb_ctrl` bitfield mirrors `IOMUXC_GPR2`; `imx_ldb_encoder_atomic_mode_set()` computes serial/DI clocks and VSYNC polarity; DT bus-format parsing via `fsl,data-mapping` and `fsl,data-width`; optional external LVDS mux support through `bus_mux`.
- Dependencies: regmap/syscon, DRM bridge/connector helpers, clock framework, device tree graph, and `imx_drm_encoder_parse_of()`.
- Integration role: component bind creates LVDS encoders, attaches the downstream panel/bridge, and feeds bus format plus DI pin metadata into the CRTC atomic check path.
- Risks: dual-channel mode silently ignores the second output child; many behaviors depend on DT correctness; clock parent switching/restoration is delicate and mux-index dependent.
- Study note: `imx_ldb_encoder_enable()` and `_atomic_mode_set()` together define the actual LVDS routing model; read both, not just the mode-set path.

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/imx-tve.c`
- Purpose: TVE/VGA output driver for i.MX53, currently effectively VGA-only.
- Important symbols/config: `struct imx_tve`; custom `tve_di` clock derived from TVE sample-rate bits; `tve_setup_vga()` programs DAC gain and RGB output mode; connector gets EDID over optional `ddc-i2c-bus`.
- Dependencies: regmap MMIO clock-backed access, regulator for DAC supply, TVE IRQ, clock framework, and DRM encoder/connector helpers.
- Integration role: component bind contributes a TVDAC/DAC-style encoder plus VGA connector, and atomic check passes bus format plus DI pin selections into the CRTC.
- Risks: `tve_setup_tvout()` is unimplemented and probe rejects non-VGA modes; mode validation depends on exact clock rounding; hardware identity check relies on a fixed reset register value.
- Study note: the interesting part is the local clock provider (`clk_tve_di_*`) used to let the IPU DI derive its clocking from TVE hardware constraints.

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/ipuv3-crtc.c`
- Purpose: DRM CRTC implementation backed by IPUv3 DI/DC/PRG hardware.
- Important symbols/config: `struct ipu_crtc`; atomic enable/disable sequences around `ipu_prg`, `ipu_dc`, `ipu_di`; IRQ handler signals vblank and delays event delivery until plane updates are no longer pending.
- Dependencies: IPUv3 DC/DI/PRG/plane APIs, DRM atomic helpers, and `imx_crtc_state` metadata from encoders/bridges.
- Integration role: central modeset block for IPUv3, consuming adjusted modes and bus metadata to initialize DI sync and coordinating plane lifetimes with vblank/event flow.
- Risks: disable ordering matters to avoid hung IDMAC/DC state; `ipu_crtc_mode_set_nofb()` mutates timing for 8-pixel alignment; event delivery assumes plane pending-state accounting is correct.
- Study note: focus on `mode_set_nofb()` plus atomic enable/disable; that is where external encoder constraints become actual DI/DC programming.

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/ipuv3-plane.c`
- Purpose: IPUv3 plane implementation, covering address math for many pixel formats, PRG/PRE usage, IDMAC/DMFC/DP programming, deferred disable, and PRE assignment policy.
- Important symbols/config: `struct ipu_plane_state { use_pre; }`; supported format arrays; `ipu_plane_atomic_check()` enforces alignment/stride/multiplanar constraints and may force `crtc_state->mode_changed`; `ipu_planes_assign_pre()` allocates scarce PRE channels.
- Dependencies: DRM atomic/framebuffer DMA helpers and broad IPUv3 block APIs (`idmac`, `cpmem`, `dmfc`, `dp`, `prg`).
- Integration role: translates DRM plane state into IPU DMA descriptors/channels; also informs master atomic policy through PRE assignment and forced modesets.
- Risks: format-specific buffer-offset rules are strict and hardware-driven; many updates intentionally escalate to full modesets; PRE assignment is global-per-atomic-state and can fail tiled scans if resources are exhausted.
- Study note: distinguish the two fast paths in `ipu_plane_atomic_update()`: pure buffer flip when no modeset is needed, versus full channel reprovisioning.

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/ipuv3-plane.h`
- Purpose: public IPUv3 plane structure and helper declarations.
- Important symbols/config: `struct ipu_plane` holds IPU block handles plus `dma`, `dp_flow`, and `disabling`; exports init, IRQ lookup, disable, deferred-disable, and pending-update helpers.
- Dependencies: DRM and IPUv3 opaque types.
- Integration role: shared interface between CRTC code, master atomic commit logic, and plane implementation.
- Risks: `ipu_plane_mode_set()` is declared but not implemented in the visible subset, so this header preserves some legacy API surface.
- Study note: `disabling` is central to the deferred plane-disable model used by `imx-drm-core.c`.

## `sources/bpf-next/drivers/gpu/drm/imx/ipuv3/parallel-display.c`
- Purpose: parallel display bridge/encoder driver for i.MX, with DRM bridge bus-format negotiation.
- Important symbols/config: `imx_pd_bus_fmts`; bridge callbacks for input/output bus format negotiation and atomic check; optional legacy `interface-pix-fmt` DT property overrides negotiated formats.
- Dependencies: DRM bridge/connector helpers, OF bridge lookup or legacy bridge creation, and `imx_drm_encoder_parse_of()`.
- Integration role: inserts a lightweight bridge between the IPUv3 encoder and the downstream panel/bridge, while populating `imx_crtc_state` with bus flags/format.
- Risks: it accepts only a fixed supported format set; legacy DT override can intentionally mismatch upstream/downstream formats to preserve swizzled hardware setups.
- Study note: this is mostly negotiation glue; the meaningful state transfer is `bridge_state->input_bus_cfg.format` into `imx_crtc_state`.

## `sources/bpf-next/drivers/gpu/drm/imx/lcdc/Kconfig`
- Purpose: Kconfig entry for the older i.MX LCDC DRM driver.
- Important symbols/config: `DRM_IMX_LCDC` selects KMS, display-helper, bridge-connector, and GEM DMA support.
- Dependencies: DRM core plus i.MX architecture or compile-test builds.
- Integration role: enables a separate, non-IPUv3 display stack centered on `imx-lcdc.c`.
- Risks: none in logic; feature set is intentionally smaller than the IPUv3 stack.
- Study note: this driver uses `drm_simple_display_pipe`, unlike the more component-heavy IPUv3 design.

## `sources/bpf-next/drivers/gpu/drm/imx/lcdc/Makefile`
- Purpose: Kbuild entry for the LCDC driver.
- Important symbols/config: builds `imx-lcdc.o` when `CONFIG_DRM_IMX_LCDC` is enabled.
- Dependencies: Kbuild only.
- Integration role: indicates this subsystem is a single-file driver.
- Risks: none.
- Study note: helpful contrast with the multi-file IPUv3 and Ingenic stacks.

## `sources/bpf-next/drivers/gpu/drm/imx/lcdc/imx-lcdc.c`
- Purpose: DRM driver for the older i.MX21/i.MX25 LCDC, implemented as a simple display pipe with a single primary plane.
- Important symbols/config: MMIO register map for LCDC; `imx_lcdc_update_hw_registers()` programs mode timing, pixel format, and framebuffer address; `imx_lcdc_pipe_enable()/disable()/update()/check()` form the display-pipe backend.
- Dependencies: DRM simple-KMS/display-pipe helpers, GEM DMA, bridge discovery, vblank core, DMA addressing, and three clocks (`ipg`, `ahb`, `per`).
- Integration role: self-contained DRM device that attaches one downstream bridge connector and drives scanout directly from DMA memory.
- Risks: hardware lacks an explicit enable bit, so the driver “resets” by clock-cycling at probe; register writes sometimes require PER clock disabled; mode limits are strict (`64..1024`, width multiple of 16).
- Study note: pay attention to the clock sequencing comments; they explain several non-obvious enable/update choices.

## `sources/bpf-next/drivers/gpu/drm/ingenic/Kconfig`
- Purpose: Kconfig for Ingenic DRM support, optional IPU second-primary-plane support, and optional DW-HDMI wrapper.
- Important symbols/config: `DRM_INGENIC`; `DRM_INGENIC_IPU`; `DRM_INGENIC_DW_HDMI`; selects bridge/KMS/display-helper/GEM DMA/regmap infrastructure.
- Dependencies: MIPS or compile-test, CMA, OF, COMMON_CLK, DRM core; DW-HDMI support is limited to `MACH_JZ4780`.
- Integration role: defines which parts of the Ingenic display stack are compiled and whether the LCD controller runs standalone or with an IPU component.
- Risks: enabling IPU changes topology and atomic constraints materially.
- Study note: unlike the i.MX IPUv3 stack, the optional IPU here is modeled as an extra plane layered into one LCDC driver.

## `sources/bpf-next/drivers/gpu/drm/ingenic/Makefile`
- Purpose: build rules for the Ingenic DRM subsystem.
- Important symbols/config: `ingenic-drm-drv.o` is always part of `ingenic-drm.o`; `ingenic-ipu.o` is conditionally linked into the same module; DW-HDMI builds separately.
- Dependencies: Kbuild.
- Integration role: shows the main LCD controller driver is the module root, with IPU as an optional component.
- Risks: none.
- Study note: the conditional link of `ingenic-ipu.o` hints that the main driver can operate with or without component matching.

## `sources/bpf-next/drivers/gpu/drm/ingenic/ingenic-drm-drv.c`
- Purpose: full Ingenic JZ47xx DRM/KMS driver: DRM device, planes/CRTC, bridge integration, DMA descriptor programming, palette support, pixel clock handling, and optional IPU/component integration.
- Important symbols/config: `struct ingenic_drm`; SoC capability table `struct jz_soc_info`; per-atomic private state `use_palette`; `ingenic_dma_hwdesc`/`ingenic_dma_hwdescs`; custom bridge wrapper `struct ingenic_drm_bridge`.
- Dependencies: regmap MMIO, clocks and rate notifiers, reserved memory, DRM atomic/bridge/GEM DMA helpers, optional IPU component, and bus-format negotiation.
- Integration role: owns the entire LCD controller path, exposes F1 primary and optional F0 overlay planes, configures DMA descriptor chains, applies mode timing, handles vblank, and attaches downstream panels/bridges.
- Risks: complex cross-cutting state: palette use is tracked in a private atomic object; pixel clock changes are synchronized with vblank using a notifier and mutex; `no_vblank` disables vblank if all planes are off; SoC quirks materially alter behavior (`map_noncoherent`, `plane_f0_not_working`, extended descriptors).
- Study note: this file is easiest to understand by splitting it into four concerns: atomic state policy, plane descriptor programming, bridge/bus-format handling, and SoC capability tables.

## `sources/bpf-next/drivers/gpu/drm/ingenic/ingenic-drm.h`
- Purpose: register definitions, bitfields, and small private API for the Ingenic DRM driver.
- Important symbols/config: full LCDC register map (`JZ_REG_LCD_*`), control/state/OSD/descriptor bit definitions, and helper prototypes for plane config/disable plus noncoherent-mapping policy.
- Dependencies: Linux bitops/types and external `ingenic_ipu_driver_ptr`.
- Integration role: shared hardware contract between the main driver and optional companion code.
- Risks: many packed fields are hand-coded shifts/masks; wrong use would silently misprogram hardware.
- Study note: this header is the key reference when decoding the hardware writes in `ingenic-drm-drv.c`.

## `sources/bpf-next/drivers/gpu/drm/ingenic/ingenic-dw-hdmi.c`
- Purpose: Ingenic-specific wrapper around generic DW-HDMI for JZ4780.
- Important symbols/config: MPLL/current/PHY tables mirror other vendor wrappers; `ingenic_dw_hdmi_mode_valid()` restricts clocks to `13.5..216 MHz`; `output_port = 1` in `dw_hdmi_plat_data`.
- Dependencies: DW-HDMI core and OF platform probing.
- Integration role: standalone platform driver that instantiates the generic DW-HDMI core with Ingenic tuning data.
- Risks: same hard ceiling mismatch noted in comments: hardware may do more than the driver tables describe.
- Study note: intentionally thin wrapper; unlike `dw_hdmi-imx.c`, it does not participate in a custom DRM component bind path.
