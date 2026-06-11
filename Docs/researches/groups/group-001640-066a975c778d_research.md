## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_plane.c`
- Purpose: common Exynos DRM plane implementation that translates DRM atomic plane state into Exynos-local clipped/scaled coordinates, validates format/modifier/capability use, and hooks plane updates into CRTC-specific callbacks.
- Important symbols: `exynos_plane_get_size()` clips visible width/height; `exynos_plane_mode_set()` computes fixed-point `h_ratio`/`v_ratio`, clipped `src`/`crtc` rectangles in `exynos_drm_plane_state`; `exynos_drm_plane_check_format()` gates `DRM_FORMAT_MOD_SAMSUNG_64_32_TILE`; `exynos_drm_plane_check_size()` enforces no-scaling or 2x rules from plane capabilities.
- DRM integration: installs `drm_plane_funcs` and `drm_plane_helper_funcs`; `atomic_check` prepares Exynos state, `atomic_update`/`atomic_disable` dispatch to `exynos_crtc->ops`; `exynos_plane_init()` exposes zpos, blend mode, and alpha properties from `exynos_drm_plane_config`.
- Dependencies: DRM atomic/framebuffer/blend helpers plus local `exynos_drm_crtc`, framebuffer DMA/GEM support, and the Exynos plane config/state types.
- Risks/study notes: `exynos_plane_mode_set()` divides by `crtc_w`/`crtc_h` with no local zero check, so it relies on DRM core validation; modifier support is intentionally narrow; update logic assumes the CRTC backend consumes the already-clipped internal state, not raw DRM coordinates.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_plane.h`
- Purpose: minimal internal header exposing `exynos_plane_init()` to other Exynos display blocks.
- Integration role: lets CRTC/output drivers such as VIDI and Mixer create planes using shared initialization logic and capability/property setup from `exynos_drm_plane.c`.
- Dependencies: requires `struct drm_device`, `struct exynos_drm_plane`, and `struct exynos_drm_plane_config` definitions from other included headers at call sites.
- Study note: this header is intentionally thin; the real API surface and behavior live in the `.c` file and the plane/state/config structs defined elsewhere.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_rotator.c`
- Purpose: Exynos IPP rotator driver that programs a dedicated rotator block for crop + rotation + DMA read/write operations.
- Important symbols/config: `rot_context` holds MMIO base, clock, current `task`, and advertised format table; `rotator_commit()` is the IPP entrypoint; `rotator_irq_handler()` completes exactly one in-flight `exynos_drm_ipp_task`; SoC-specific `rotator_*_formats` and `drm_exynos_ipp_limit` tables define supported formats and geometry limits.
- Dependencies/integration: binds as a component, registers with Exynos IPP via `exynos_drm_ipp_register()`, registers DMA with `exynos_drm_register_dma()`, uses runtime PM and a single `"rotator"` clock, and relies on `regs-rotator.h` bitfields.
- Hardware programming: source format only distinguishes `NV12` and `XRGB8888`; buffer setup writes size/crop/address registers; destination transform encodes DRM rotation/reflection flags.
- Risks/study notes: only one task pointer exists, so concurrency/queueing is external; unsupported IRQ status maps to `-EINVAL`; no obvious guard against committing a second task before IRQ completion; limit tables are advertised to IPP but not revalidated locally in `commit()`.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_scaler.c`
- Purpose: Exynos IPP scaler/converter driver supporting crop, scale, rotate, and color conversion.
- Important symbols/config: `scaler_context`, `scaler_data`, and `scaler_format` describe clocks, MMIO, task state, and DRM-to-hardware format mapping; `scaler_commit()` resets hardware, programs source/destination geometry, ratios, rotation, CSC, timeout, and starts the engine.
- Dependencies/integration: component driver registered into the Exynos IPP framework with capabilities `CROP|ROTATE|SCALE|CONVERT`; uses runtime PM, threaded IRQ, up to 4 clocks, and `regs-scaler.h` macros; SoC match data selects clock names and exposed format/limit tables.
- Format/config details: `scaler_formats[]` covers planar/semi-planar YUV plus several RGB layouts; `exynos5420_formats[]` adds advertised per-format IPP limits and Samsung tiled-modifier support for selected formats.
- Risks/study notes: `scaler_commit()` returns immediately on reset failure after `pm_runtime_resume_and_get()`, so the runtime PM reference appears to leak on that error path; like rotator, only one `task` can be in flight; tiled handling is reduced to `modifier != 0`, so correctness depends on IPP framework validation.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_vidi.c`
- Purpose: virtual Exynos display backend (“VIDI”) that exposes a fake connector/CRTC/planes and generates synthetic vblank via a timer.
- Important symbols/config: `vidi_context` aggregates encoder, connector, CRTC, three planes, connection state, optional EDID, and a 50 Hz timer; `fake_edid_info` is used when userspace has not injected EDID; `vidi_connection_ioctl()` toggles connection and optionally imports EDID from userspace.
- DRM integration: `vidi_bind()` creates three planes through `exynos_plane_init()`, creates an Exynos CRTC of type `EXYNOS_DISPLAY_TYPE_VIDI`, then a virtual connector and simple TMDS encoder; vblank is faked by `vidi_fake_vblank_timer()`.
- Dependencies: local Exynos CRTC/plane helpers, DRM EDID/probe/vblank helpers, framebuffer DMA helper, component framework, and sysfs attribute `connection`.
- Risks/study notes: encoder helper callbacks are stubs, and `vidi_update_plane()` only logs DMA address rather than programming hardware, so this is a test/virtual path rather than a real scanout backend; `vidi_connector_destroy()` is empty, so cleanup depends on broader DRM/component lifetime handling; connection/EDID state is mutex-protected but hotplug is software-driven.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_vidi.h`
- Purpose: internal feature-gated declaration for the VIDI ioctl entrypoint.
- Important symbols: `vidi_connection_ioctl()` is available only under `CONFIG_DRM_EXYNOS_VIDI`; otherwise it is defined as `NULL` for ioctl table wiring.
- Integration role: keeps callers buildable regardless of VIDI configuration while exposing the optional userspace hotplug/EDID injection hook.
- Study note: this header is ABI-relevant to Exynos DRM ioctl dispatch but contains no implementation details.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_hdmi.c`
- Purpose: full Exynos HDMI encoder/connector/PHY driver, including mode validation, EDID/DDC, PHY programming, HDMI/DVI infoframes, CEC notifier hookup, and HDMI audio codec integration.
- Important symbols/config: `hdmi_context` is the core state object; `hdmi_driver_data` selects variant behavior (`HDMI_TYPE13/14`, APB PHY vs I2C PHY, sysreg use, clock gate/mux lists, PHY config tables); `hdmiphy_*_configs[]` are hardcoded per-pixel-clock PHY programming blobs.
- Integration: component-bound DRM encoder/connector for `EXYNOS_DISPLAY_TYPE_HDMI`; uses `pipe_clk.enable` callback (`hdmiphy_clk_enable`) so upstream CRTC code can sequence PHY power with mixer shutdown/startup; optional external DRM bridge attachment via OF graph; CEC notifier and `hdmi-codec` platform device provide side integrations.
- Dependencies: heavy use of DRM connector/EDID/infoframe helpers, GPIO HPD IRQ debounce, clocks/regulators/runtime PM, syscon regmaps, DDC I2C, optional PHY I2C client or MMIO PHY, and register macros from `regs-hdmi.h`.
- Risks/study notes: disable sequencing is intentionally split across HDMI and mixer paths, so reasoning about poweroff requires both files; `hdmi_clk_set_parents()` logs errors but keeps iterating, which can leave partial clock-parent state; supported modes are limited to those with an exact PHY config entry; variant tables and hardcoded blobs are the critical hardware-knowledge center.

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_mixer.c`
- Purpose: Exynos mixer/VP display backend for HDMI output, combining DRM planes into mixer registers and optionally using the VP block for NV12/NV21 video planes with scaling.
- Important symbols/config: `mixer_context` tracks CRTC, three planes, MMIO, clocks, flags, and variant version; `plane_configs[]` defines two graphics planes and one VP/video plane with different capability sets; `mixer_crtc_ops` implements atomic enable/disable/begin/flush, vblank, plane update/disable, and mode validation/fixup.
- Hardware programming: `mixer_graph_buffer()` handles RGB planes, format mapping, scaling-doubling flags, blending, and DMA base; `vp_video_buffer()` handles NV12/NV21, tiling, interlace address layout, source/destination geometry, and ratio registers; `mixer_commit()` programs scan mode and RGB CSC for HDMI.
- Dependencies/integration: creates the Exynos HDMI-type CRTC, registers DMA, uses runtime PM and IRQ-driven vblank, and coordinates with HDMI through `exynos_drm_pipe_clk_enable()`; relies on `regs-mixer.h` and `regs-vp.h`.
- Risks/study notes: mode validation/fixup is largely hardcoded to legacy HDMI timings for older mixer versions; sync handling depends on shadow-register state and can timeout; bind failure paths do not visibly unwind already-created planes; the VP plane exists only when variant data sets `is_vp_enabled`.

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-decon5433.h`
- Purpose: register/bitfield header for Exynos543x DECON blocks, including common, internal, and TV-specific register layouts.
- Important symbols: offset macros for window registers, blending, interrupts, timing, trigger control, CRC, and clock gating; helper macros such as `VIDTCON*_*`, `BLENDERQ_*`, `WINCONx_*`, and `SHADOWCON_Wx_PROTECT()`.
- Integration role: provides the MMIO contract other DECON driver code would use to program windows, timing, blending equations, and update triggers.
- Risks/study notes: this is macro-dense and easy to misuse; `BLEND_NEW` is defined twice, which is harmless but noisy; many field macros accept raw values with minimal masking beyond width truncation, so callers must validate ranges.

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-decon7.h`
- Purpose: register/bitfield header for DECON7-class display controllers.
- Important symbols: register offsets for `VIDCON*`, `WINCON`, shadow protection, OSD geometry, blending (`BLENDE`/`BLENDCON`), interrupts, timing, CRC, and update control; many helper macros encode x/y limits and shifts.
- Integration role: encapsulates DECON7-specific programming model distinct from `regs-decon5433.h`, especially around OSD windows and timing registers.
- Risks/study notes: macro surface contains at least one suspicious typo, `VIDW_BLKSIZE(win)` referencing `_win`; naming around `VIDINTCON1_*` bits for `VIDINTCON2/3` is easy to misread; callers must manage register-family differences carefully.

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-fimc.h`
- Purpose: register definition header for the Exynos FIMC imaging/scaler interface, including DMA, scaling, rotation/flip, offsets, capture, and writeback-related sysreg bits.
- Important symbols: large register map for source/target sizing, DMA address banks, scaler ratios, input/output offsets, DMA tiling modes, image effects, and multi-buffer address selection; helper macros like `EXYNOS_CIOYSA(x)`/`EXYNOS_CIIYSA(x)` abstract ping-pong buffer register layout.
- Integration role: this is the low-level ABI for any FIMC-based DRM/IPP driver code to program capture/scaling/writeback pipelines.
- Risks/study notes: many macros are raw shifts with little masking; some fields and names look typo-prone (`CIWDOFST2_WINVEROFST2_MASK` shares the high-bit shift of HOR), so driver code must be audited alongside the hardware manual; the header also encodes writeback sysreg bits, not just block-local MMIO.

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-gsc.h`
- Purpose: register definition header for the Exynos G-Scaler block.
- Important symbols: control/IRQ/config registers for input/output format, cropping, scaling ratios, buffer addresses, tiled modes, filter coefficient RAM, and bus/QoS settings; format bits distinguish RGB/YUV layouts, tiling, rotation, and local-vs-memory paths.
- Integration role: this defines the hardware contract for a GSC-based DRM/IPP driver to set crop/scale/rotate and DMA buffers.
- Risks/study notes: the header is broad and stateful, with separate input/output address banks and queueing semantics; many mode bits are interdependent, so misuse is easy without higher-level validation; sysreg writeback selection bits at the end show cross-block coupling.

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-hdmi.h`
- Purpose: shared register/bitfield header for Samsung HDMI controller, timing generator, I2S audio, packet/infoframe, HDCP, PHY, and PMU/sysreg control.
- Important symbols: split base macros (`HDMI_CTRL_BASE`, `HDMI_CORE_BASE`, `HDMI_I2S_BASE`, `HDMI_TG_BASE`) plus large families for timing, infoframes, I2S channel-status, PHY control, and HDMI 1.3 vs 1.4 register differences.
- Integration role: `exynos_hdmi.c` depends heavily on this file for all MMIO programming, including mapped cross-version pseudo-register IDs resolved by `hdmi_map_reg()`.
- Risks/study notes: some symbolic names overlap across HDMI revisions, so callers must understand whether a register is directly versioned or mapped through `hdmi_reg_map`; audio and packet sections are especially easy to mis-sequence without the driver logic.

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-mixer.h`
- Purpose: register/bitfield header for the Exynos Mixer graphics compositor.
- Important symbols: register offsets for status/config/layer setup/background/CSC, per-graphic-window parameterized macros, shadow register mirrors, and layer/blending masks such as `MXR_GRP_CFG_*`, `MXR_LAYER_CFG_*`, and `MXR_CFG_*`.
- Integration role: used by `exynos_mixer.c` to program graphics windows, layer priority, blending, RGB output mode, scan mode, and sync behavior.
- Risks/study notes: `MXR_MASK`/`MXR_MASK_VAL` make the header flexible but opaque; callers must know which windows are graphics vs video and which bits vary by mixer version.

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-rotator.h`
- Purpose: compact register definition header for the Exynos rotator block.
- Important symbols: offsets and masks for IRQ enable/status, format selection, flip/rotation bits, buffer addresses/sizes, crop position/size, and alignment/min/max helper macros.
- Integration role: `exynos_drm_rotator.c` uses it directly to program source/destination DMA and transform state.
- Risks/study notes: format support in the header is broader than what the driver actually switches on; helper macros like `ROT_ALIGN`, `ROT_MIN`, and `ROT_MAX` are generic and must be applied carefully.

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-scaler.h`
- Purpose: register definition header for the Exynos scaler hardware.
- Important symbols: source/destination config/addresses/spans/positions, scale ratios, rotation, coefficient memories, CSC, timeout, blending, fill color, queue status, CRC, and shadow offset; helper macros `SCALER_GET/SET` encode/decode packed fields.
- Integration role: `exynos_drm_scaler.c` uses these macros for virtually every programmed register and interrupt/status check.
- Risks/study notes: this header exposes a large programming model, including features not exercised in the visible driver path such as coefficient RAM, blending, fill, and address queues; callers must keep shadow vs no-shadow register behavior straight.

## `sources/bpf-next/drivers/gpu/drm/exynos/regs-vp.h`
- Purpose: register/bitfield header for the Exynos video processor used by the mixer for video planes.
- Important symbols: enable/reset/shadow update, mode selection for NV12/NV21 and tiled/linear memory, image sizes, source/destination geometry, scaling ratios, filter tables, and endian mode.
- Integration role: `exynos_mixer.c` uses it to configure the VP-backed overlay plane, especially for NV12/NV21 scanout with scaling/interlace handling.
- Risks/study notes: the header is smaller than others but still tightly coupled to interlace/tiled behavior; its mask macros assume caller-supplied values already fit hardware limits.

## `sources/bpf-next/drivers/gpu/drm/fsl-dcu/Kconfig`
- Purpose: Kconfig entry for the Freescale DCU DRM driver.
- Important configuration: `DRM_FSL_DCU` is a tristate requiring `DRM`, `OF`, `ARM`, and `COMMON_CLK`; it selects backlight, GEM DMA helper, KMS helper, panel, regmap MMIO, videomode helpers, and `MFD_SYSCON` on LS1021A.
- Integration role: defines the build/runtime feature envelope for the `fsl-dcu-drm` module and declares that the driver depends on device tree and clock infrastructure.
- Study note: the selects imply a fairly standard simple-display-controller stack using DMA-backed framebuffers and DT-described panels.

## `sources/bpf-next/drivers/gpu/drm/fsl-dcu/Makefile`
- Purpose: build manifest for the Freescale DCU DRM module.
- Important symbols/config: `fsl-dcu-drm-y` aggregates driver, KMS, RGB output, plane, CRTC, and timing controller objects; `obj-$(CONFIG_DRM_FSL_DCU)` emits `fsl-dcu-drm.o`.
- Integration role: shows that the CRTC file here is one piece of a multi-file DRM driver, with plane and RGB connector logic split into sibling compilation units.
- Study note: useful for code navigation because it reveals the local module boundary and likely entrypoints.

## `sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_crtc.c`
- Purpose: DRM CRTC implementation for the Freescale DCU controller, handling mode programming, enable/disable, register commit, and vblank event delivery.
- Important symbols: `fsl_dcu_drm_crtc_atomic_flush()` pushes register updates via `DCU_UPDATE_MODE_READREG` and arms/sends pending vblank events; `fsl_dcu_drm_crtc_mode_set_nofb()` translates DRM mode plus connector bus flags into DCU sync/polarity/timing registers using `videomode`; `fsl_dcu_drm_crtc_create()` initializes planes and the CRTC.
- Dependencies/integration: depends on `struct fsl_dcu_drm_device` holding `regmap`, `pix_clk`, connector, and `drm`; uses DRM atomic/vblank helpers and regmap-backed MMIO rather than raw `readl/writel`.
- Behavior: enable path prepares the pixel clock, switches DCU mode to normal, commits registers, and enables vblank; disable path disables planes on the CRTC, turns off vblank, sets DCU mode off, commits, and ungates the pixel clock.
- Risks/study notes: `clk_prepare_enable()` and `clk_set_rate()` return values are ignored in visible paths; `fsl_dcu_drm_init_planes()` is called before primary-plane creation, so full plane topology depends on external file behavior not shown here.

## `sources/bpf-next/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_crtc.h`
- Purpose: internal declaration header for Freescale DCU CRTC creation.
- Important symbols: `fsl_dcu_drm_crtc_create(struct fsl_dcu_drm_device *fsl_dev)`.
- Integration role: exposes the CRTC-construction entrypoint to the rest of the `fsl-dcu-drm` module.
- Study note: like the Exynos mini-headers, it is intentionally narrow; the actual CRTC contract is defined by the `.c` file and the device struct elsewhere.
