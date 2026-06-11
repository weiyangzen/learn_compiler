## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_dispc.c`
- Purpose: core DISPC hardware backend for TI DSS. It encodes SoC-specific feature tables (`dispc_*_feats`), register layouts, IRQ translation, video port/plane programming, scaling/CSC/gamma setup, OLDI control, runtime PM, reset, and low-level init.
- Important symbols/config: `struct dispc_device` is the private hardware state; `dispc_common_regmap` plus `tidss_*_common_regs[]` abstract per-SoC register offsets; `dispc_*_feats` describe VP/plane counts, bus types, scaling limits, gamma precision, and plane order; `dispc_color_formats[]`, `dispc_bus_formats[]`, CSC tables, and scaler coefficient selection drive format validation/programming.
- Dependencies/integration: consumes DRM state from CRTC/plane paths (`drm_crtc_state`, `drm_plane_state`), uses `tidss_scale_coefs`, IRQ packing from `tidss_irq.h`, feature declarations from `tidss_dispc.h`, register macros from `tidss_dispc_regs.h`, and is called by KMS/IRQ/PM paths in `tidss_*`. DT resources and clocks are mapped in `dispc_init()`.
- Risks/study notes: heavy SoC branching means subrevision mismatches are high-impact; several behaviors are hardcoded or documented as partial (`J721E` routing, `AM65x` OLDI assumptions, `K2G` scaling quirk, bandwidth estimate assumes `bpp = 4`); `dispc_vid_calc_scaling()` and CSC/gamma writers are the main state-to-register translation hotspots; erratum `i2000` dynamically disables YUV formats.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_dispc.h`
- Purpose: public DISPC interface and capability model shared by the TIDSS driver.
- Important symbols/config: `struct dispc_features`, `struct dispc_features_scaling`, `struct dispc_vid_info`, `enum dispc_vp_bus_type`, `enum dispc_dss_subrevision`, and `struct dispc_errata` define the hardware description used across probe/KMS paths; extern `dispc_*_feats` provide SoC match data.
- Dependencies/integration: exports the operational entry points used by CRTC/plane/IRQ/OLDI/PM code (`dispc_vp_*`, `dispc_plane_*`, `dispc_set_irqenable`, `dispc_init`, etc.); depends on DRM color management types and `tidss_drv.h`.
- Risks/study notes: this header is the contract boundary for the whole backend; `vid_order`, `vp_bus_type`, and scaling limits are particularly important because other files assume they are authoritative and internally consistent.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_dispc_regs.h`
- Purpose: register and bitfield catalog for DISPC common, plane, overlay, VP, and OLDI blocks, with indirection for per-SoC common-register offsets.
- Important symbols/config: `enum dispc_common_regs`, `REG()`/`DSS_*`/`DISPC_*` macros, plane/overlay/VP register offsets, and OLDI mode constants (`OLDI_*`, `enum oldi_mode_reg_val`).
- Dependencies/integration: `tidss_dispc.c` relies on this file for almost every MMIO access; common-register macros depend on `dispc_common_regmap` being initialized to the selected SoC table before use.
- Risks/study notes: the split between symbolic register names and runtime-selected offsets is powerful but brittle; wrong common regmap selection corrupts all common-block IO, while plane/VP offsets remain fixed.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_drv.c`
- Purpose: top-level platform DRM driver for TIDSS. It wires probe/remove/shutdown, runtime PM, device registration, DISPC init, OLDI init, KMS setup, IRQ install, and fbdev/client setup.
- Important symbols/config: `tidss_driver` declares GEM DMA + modeset + atomic support; `tidss_of_table` maps DT compatibles directly to `dispc_*_feats`; runtime helpers `tidss_runtime_get/put()` are the PM entry points used by commit code.
- Dependencies/integration: orchestrates `dispc_init()`, `tidss_oldi_init()`, `tidss_modeset_init()`, and `tidss_irq_install()` in probe order; PM resume/suspend delegate into `dispc_runtime_*()`.
- Risks/study notes: `pm_runtime_enable()` happens after `tidss_oldi_init()`, so pre-PM init paths must stay safe; non-PM builds manually call DISPC resume/suspend; error unwind is mostly explicit, so probe-order changes need careful rollback updates.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_drv.h`
- Purpose: shared TIDSS driver-private definitions.
- Important symbols/config: `struct tidss_device` stores the DRM device, SoC feature pointer, DISPC handle, external-VP-clock flags, CRTC/plane/OLDI arrays, IRQ number, and `irq_mask` protected by `irq_lock`; `TIDSS_MAX_PORTS/PLANES/OLDI_TXES` fix array sizing.
- Dependencies/integration: included by nearly every TIDSS source file; `to_tidss()` and `dispc_irq_t` unify private casting and interrupt-mask typing.
- Risks/study notes: the static maxima shape array indexing across the driver, so feature tables must never exceed them; `is_ext_vp_clk[]` is a key coordination point with OLDI and VP clock validation.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_encoder.c`
- Purpose: bridge-facing encoder wrapper for TIDSS display outputs.
- Important symbols/config: `struct tidss_encoder` bundles a DRM bridge, encoder, downstream connector, next bridge, and backpointer to `tidss`; `tidss_bridge_atomic_check()` captures sink/bridge input bus format and flags into `tidss_crtc_state`.
- Dependencies/integration: created from KMS setup per active output pipe; attaches an internal bridge first, then the downstream bridge chain, then a `drm_bridge_connector`.
- Risks/study notes: bus format propagation is simple-first-choice logic (`di->bus_formats[0]` fallback), so multi-format sinks depend on bridge-state negotiation; missing bus format information is a hard error.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_encoder.h`
- Purpose: encoder factory declaration.
- Important symbols/config: `tidss_encoder_create()` is the only exported API.
- Dependencies/integration: used by `tidss_kms.c` when constructing per-pipe encoder chains.
- Risks/study notes: minimal API surface; all encoder behavior lives in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_irq.c`
- Purpose: TIDSS IRQ masking, vblank enable/disable, top-half dispatch, and resume-time reprogramming.
- Important symbols/config: `tidss_irq_update()` writes `tidss->irq_mask` into hardware; handler decodes aggregated DISPC IRQ bits and fans them out to CRTC vblank/frame-done/error callbacks and plane underflow reporting.
- Dependencies/integration: relies on `dispc_read_and_clear_irqstatus()` and `dispc_set_irqenable()` for hardware interaction; uses plane/crtc arrays populated by KMS init.
- Risks/study notes: `tidss_irq_install()` computes an initial software mask but does not itself program hardware, so effective enablement depends on later resume/update paths; all register accesses are serialized under `irq_lock`.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_irq.h`
- Purpose: packed IRQ namespace for DISPC sources.
- Important symbols/config: macros such as `DSS_IRQ_VP_FRAME_DONE(ch)`, `DSS_IRQ_VP_SYNC_LOST(ch)`, `DSS_IRQ_PLANE_FIFO_UNDERFLOW(plane)`, plus `DSS_IRQ_VP_MASK()` and `DSS_IRQ_PLANE_MASK()` define the driver’s synthetic IRQ bit layout.
- Dependencies/integration: both the DISPC backend and IRQ handler depend on this packed representation to translate per-register status into one `dispc_irq_t`.
- Risks/study notes: comments document the bit assignment contract; changing `TIDSS_MAX_PORTS` would implicitly move plane-bit numbering.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_kms.c`
- Purpose: KMS assembly and atomic-commit policy for TIDSS.
- Important symbols/config: `tidss_atomic_commit_tail()` open-codes bridge/CRTC enable-disable ordering so OLDI/DSI style bridges can pre-enable before the CRTC; `tidss_atomic_check()` marks affected planes when plane position/z-order changes require full plane repositioning.
- Dependencies/integration: builds pipes from `drm_of_find_panel_or_bridge()`, `dispc_plane_formats()`, `tidss_plane_create()`, `tidss_crtc_create()`, and `tidss_encoder_create()`; mode config hooks use standard DRM atomic helpers.
- Risks/study notes: pipe creation is constrained by connected outputs and `feat->vid_order`; `max_width/max_height` are permissive (8096) versus hardware validation happening later in DISPC/CRTC paths.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_kms.h`
- Purpose: KMS init declaration.
- Important symbols/config: `tidss_modeset_init()`.
- Dependencies/integration: called from `tidss_drv.c` after DISPC/OLDI init.
- Risks/study notes: intentionally tiny header; most behavior is internal to `tidss_kms.c`.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_oldi.c`
- Purpose: dedicated OLDI/LVDS bridge driver layered on top of TIDSS for newer DT-described transmitters.
- Important symbols/config: `struct tidss_oldi` tracks link type, chosen bus format, companion transmitter, parent VP, serial clock, and syscon regmap; `oldi_bus_formats[]` maps output LVDS bus formats to internal DSS input formats and register encoding; `get_oldi_mode()` infers single/dual/clone topology from DT links.
- Dependencies/integration: plugs into DRM bridge atomic hooks, sets `tidss->is_ext_vp_clk[parent_vp]`, calls `tidss_configure_oldi()/tidss_disable_oldi()`, and uses syscon power control registers from `tidss_oldi.h`.
- Risks/study notes: clone mode is explicitly rejected despite partial config code; bridge creation skips secondary dual-link OLDI nodes and never exposes them as DRM bridges; mode validation only checks serial-clock roundability; DT topology parsing is the central study area.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_oldi.h`
- Purpose: OLDI-specific constants and API.
- Important symbols/config: input/output port indices, control-register offsets (`OLDI_PD_CTRL`), power-bit macros, and `enum tidss_oldi_link_type`.
- Dependencies/integration: shared between `tidss_oldi.c` and low-level DISPC OLDI code.
- Risks/study notes: link-type enum drives many control-flow decisions in `tidss_oldi.c`; unsupported/secondary modes are intentionally part of the state model.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_plane.c`
- Purpose: DRM plane object implementation for TIDSS planes.
- Important symbols/config: atomic check enforces chroma-subsampling alignment, integer source sizes, visibility semantics, and delegates hardware-specific validation to `dispc_plane_check()`; update/enable/disable map directly to `dispc_plane_setup()`/`dispc_plane_enable()`.
- Dependencies/integration: `tidss_plane_create()` configures zpos, color encoding/range properties, alpha, and blend-mode properties based on generic capabilities rather than per-plane tables.
- Risks/study notes: primary and overlay planes share most logic; format change does not itself force modeset here, unlike tilcdc; property exposure is broader than some hardware combinations may support, so `dispc_plane_check()` remains the real guardrail.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_plane.h`
- Purpose: plane-private type declaration and helper prototypes.
- Important symbols/config: `struct tidss_plane` only adds `hw_plane_id` to `struct drm_plane`; `to_tidss_plane()` is the standard cast helper.
- Dependencies/integration: used by KMS creation and IRQ error reporting.
- Risks/study notes: the plane object is intentionally thin because most hardware state lives in DISPC programming.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_scale_coefs.c`
- Purpose: static scaler FIR coefficient repository plus selector logic.
- Important symbols/config: numerous precomputed `coef3_*` and `coef5_*` tables keyed by approximate scale ratio buckets; `tidss_get_scale_coefs()` converts DISPC `firinc` to an `inc` bucket and returns 3-tap or 5-tap tables.
- Dependencies/integration: consumed by `dispc_vid_calc_scaling()`/`dispc_vid_set_scaling()` in the DISPC backend.
- Risks/study notes: table choice for strong upscaling is explicitly non-linear (`M11/M16/M19` substituted for small `inc` to reduce artifacts); missing buckets log an error and return `NULL`, so caller robustness matters.

## `sources/bpf-next/drivers/gpu/drm/tidss/tidss_scale_coefs.h`
- Purpose: scaler coefficient type and selector declaration.
- Important symbols/config: `struct tidss_scale_coefs` packs `c2/c1/c0` taps in the exact shape expected by the register writer.
- Dependencies/integration: shared solely with DISPC scaler code.
- Risks/study notes: data layout mirrors register programming, so changing tap counts would cascade into hardware write logic.

## `sources/bpf-next/drivers/gpu/drm/tilcdc/Kconfig`
- Purpose: build-time configuration for the TI LCDC DRM driver and legacy panel compatibility support.
- Important symbols/config: `DRM_TILCDC` selects the DMA/KMS/bridge/panel helper stack; `DRM_TILCDC_PANEL_LEGACY` gates early-boot DT overlay translation from deprecated `"ti,tilcdc,panel"` nodes.
- Dependencies/integration: the legacy option depends on OF, PM, overlay support, and `DRM_PANEL_SIMPLE`.
- Risks/study notes: enabling legacy support changes live DT behavior at boot, not just driver code paths.

## `sources/bpf-next/drivers/gpu/drm/tilcdc/Makefile`
- Purpose: object composition for the tilcdc driver.
- Important symbols/config: `ccflags-y += -Werror` unless `KCFLAGS` already contains `-W`; `tilcdc-y` builds the core from plane/crtc/encoder/driver objects; legacy panel support adds both C and generated `.dtbo.o`.
- Dependencies/integration: Kconfig options control whether the legacy overlay object is linked.
- Risks/study notes: the local `-Werror` makes this directory sensitive to compiler warning changes.

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_crtc.c`
- Purpose: single-CRTC hardware implementation for TI LCDC, including mode programming, palette bootstrap, runtime enable/disable, vblank handling, and recovery from sync-loss storms.
- Important symbols/config: `struct tilcdc_crtc` tracks runtime state, flip event, frame-done waitqueue, palette DMA buffer, last-vblank timestamp, pending fb, and recovery work; `tilcdc_crtc_set_mode()` programs DMA, timing, clock, palette, and scanout; `tilcdc_crtc_irq()` handles EOF/vblank, underflow, palette load completion, sync loss, and frame done.
- Dependencies/integration: relies on `tilcdc_regs.h` MMIO helpers, DMA GEM framebuffers, one primary plane, runtime PM, and optional cpufreq-driven reclocking from the parent driver.
- Risks/study notes: palette loading is mandatory even for true-color modes; page-flip timing uses a safety-threshold heuristic near vblank; revision 1 and 2 diverge substantially in IRQ model and reset handling; sync-loss recovery on rev2 escalates to queued full disable/enable after repeated faults.

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_drv.c`
- Purpose: top-level platform DRM driver for tilcdc.
- Important symbols/config: selects format sets based on hardware revision and `"blue-and-red-wiring"` DT property; reads `max-bandwidth`, `max-width`, and `max-pixelclock`; sets FIFO threshold per SoC variant; registers cpufreq notifier on supported builds.
- Dependencies/integration: probes MMIO/clock/IRQ, initializes CRTC then encoder, installs IRQ wrapper delegating to `tilcdc_crtc_irq()`, starts KMS polling, and registers DRM/fbdev client setup with chosen default color depth.
- Risks/study notes: format exposure is DT-sensitive and partly compatibility-driven (`legacy_formats` fallback); mode checking is split across generic atomic and CRTC-specific validation; revision detection depends on reading `LCDC_PID_REG` under runtime PM.

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_drv.h`
- Purpose: shared private definitions for tilcdc.
- Important symbols/config: `struct tilcdc_drm_private` stores MMIO, clock, revision, mode limits, format list, workqueue, single CRTC/encoder/connector pointers, and IRQ state; default bandwidth/pixelclock/max-width macros encode key policy.
- Dependencies/integration: included by all tilcdc sources and by `tilcdc_regs.h` helper accessors.
- Risks/study notes: this driver is architecturally single-pipeline; many files assume exactly one CRTC and one encoder/connector.

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_encoder.c`
- Purpose: bridge attachment layer for tilcdc.
- Important symbols/config: `tilcdc_encoder_create()` discovers a single downstream bridge from OF, allocates a simple encoder, and `tilcdc_attach_bridge()` creates a bridge connector attached to that encoder.
- Dependencies/integration: integrated by `tilcdc_drv.c`; uses `priv->encoder` and `priv->connector` as singleton outputs.
- Risks/study notes: no bridge means probe continues with `0`, but later probe code treats missing connector as `-EPROBE_DEFER`; output routing is fixed to CRTC 0.

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_encoder.h`
- Purpose: encoder creation declaration.
- Important symbols/config: `tilcdc_encoder_create()`.
- Dependencies/integration: used only by the tilcdc platform driver.
- Risks/study notes: header guard name/comment mismatch (`EXTERNAL` vs `SLAVE`) is harmless but signals legacy evolution.

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_panel_legacy.c`
- Purpose: early-boot compatibility shim that overlays a modern `panel-dpi` style node and copies properties from deprecated `"ti,tilcdc,panel"` DT bindings.
- Important symbols/config: embedded DTBO symbols `__dtbo_tilcdc_panel_legacy_begin/end`, `tilcdc_panel_copy_props()`, and `subsys_initcall(tilcdc_panel_legacy_init)` perform the transformation before driver probe.
- Dependencies/integration: uses OF overlay/changset APIs and requires both a matching tilcdc controller node and legacy panel node to be available.
- Risks/study notes: it mutates the live device tree and removes the old `compatible` property to prevent the legacy driver match; only selected panel-info fields are translated (`invert-pxl-clk`, `sync-edge`), so semantics outside those copied properties are intentionally narrow.

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_plane.c`
- Purpose: primary-plane implementation for tilcdc.
- Important symbols/config: `tilcdc_plane_atomic_check()` enforces full-screen, origin-zero, exact-pitch scanout and flags `crtc_state->mode_changed` on pixel-format changes; `tilcdc_plane_atomic_update()` delegates fb flips to `tilcdc_crtc_update_fb()`.
- Dependencies/integration: tightly coupled to the single tilcdc CRTC and its full-frame scanout model; plane formats come from `priv->pixelformats`.
- Risks/study notes: there is no overlay/scaling/cropping model here; pixel format changes require modeset because hardware mode programming depends on framebuffer format.

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_regs.h`
- Purpose: LCDC register definitions plus MMIO helper accessors for tilcdc.
- Important symbols/config: status/IRQ bits, DMA control, raster timing/control, revision-2 interrupt and clock registers, and helpers like `tilcdc_write()`, `tilcdc_write64()`, `tilcdc_read_irqstatus()`, and `tilcdc_clear_irqstatus()`.
- Dependencies/integration: used throughout tilcdc CRTC/driver code; `tilcdc_irqstatus_reg()` hides rev1 vs rev2 differences.
- Risks/study notes: the `tilcdc_write64()` fast path relies on platform/compiler properties to keep base+ceiling writes atomic enough; rev-specific register semantics are mixed into common helpers.

## `sources/bpf-next/drivers/gpu/drm/tiny/Kconfig`
- Purpose: Kconfig menu for many tiny DRM drivers, including `DRM_APPLETBDRM`.
- Important symbols/config: `DRM_APPLETBDRM` depends on DRM, USB, MMU, and x86/COMPILE_TEST, and selects shmem/KMS helpers; other entries in this file are unrelated tiny drivers.
- Dependencies/integration: this file is the build-time gateway for `appletbdrm.c`; the selects explain its reliance on GEM shmem and KMS helpers.
- Risks/study notes: only the Apple Touch Bar option is relevant to the supplied source subset; the rest are neighboring menu entries, not integration dependencies.

## `sources/bpf-next/drivers/gpu/drm/tiny/Makefile`
- Purpose: object list for tiny DRM drivers.
- Important symbols/config: `obj-$(CONFIG_DRM_APPLETBDRM) += appletbdrm.o`.
- Dependencies/integration: ties the Apple Touch Bar driver to its Kconfig option alongside many unrelated tiny drivers.
- Risks/study notes: no per-directory special flags or generated objects here.

## `sources/bpf-next/drivers/gpu/drm/tiny/appletbdrm.c`
- Purpose: USB DRM/KMS driver for Apple Touch Bar displays. It negotiates a proprietary bulk-USB protocol, exposes a single fixed mode, and uploads only damaged framebuffer regions.
- Important symbols/config: protocol structs (`appletbdrm_msg_*`, `appletbdrm_frame`, request footer), `struct appletbdrm_device`, and `struct appletbdrm_plane_state` are central; constants enforce 24bpp `BGR888` device semantics despite protocol reporting `RGBA`; plane atomic check precomputes a USB request buffer from damage clips, and update flushes those clips with optional `XRGB8888` conversion.
- Dependencies/integration: uses USB bulk endpoints, DRM shmem/shadow-plane helpers, fixed connector/CRTC/encoder objects, and `drm_dev_register()`; probe sequence is `get_information -> signal_readiness -> setup_mode_config -> register -> clear_display`.
- Risks/study notes: device protocol contains many undocumented fields (`unk_*`), so correctness depends on empirical structure layout; readiness-signal handling is explicitly retry-based; the device’s coordinate system swaps axes and inverts Y, making damage translation a key study point; shutdown clears the display because content persists across boots.
