## `sources/bpf-next/drivers/media/platform/ti/cal/cal-video.c`
- Purpose: V4L2 video-node layer for CAL capture contexts. It implements ioctl handlers, vb2 queue ops, stream start/stop, and video-device registration/cleanup around `struct cal_ctx`.
- Important symbols: legacy vs media-controller ioctl tables (`cal_ioctl_legacy_ops`, `cal_ioctl_mc_ops`), format helpers (`find_format_by_pix/code`, `cal_calc_format_size`, `cal_mc_try_fmt`), vb2 ops (`cal_queue_setup`, `cal_start_streaming`, `cal_stop_streaming`), and registration/init entry points (`cal_ctx_v4l2_init`, `cal_ctx_v4l2_register`).
- Dependencies: V4L2 core/ioctl/vb2 APIs, media-controller graph helpers, runtime PM, DMA-contig buffers, and CAL core helpers from `cal.c`/`cal.h` such as `cal_ctx_prepare()`, `cal_ctx_start()`, `cal_ctx_stop()`, `cal_camerarx_get_phy_from_entity()`, and the global `cal_formats` table.
- Integration role: this is the userspace-facing capture endpoint. In legacy mode it mirrors subdev formats and controls from `ctx->phy->source`; in MC mode it exposes broader sink-side format negotiation and dynamically links video nodes to PHY source pads.
- Risks: strict format matching in `cal_video_check_format()` can fail streaming if the upstream active-state format drifts; `cal_start_streaming()` assumes at least one queued buffer after vb2 admission; legacy `s_fmt` touches both source and `ctx->phy->subdev`, so format propagation is sensitive to subdev behavior; MC mode clamps locally and relies on graph consistency instead of doing format conversion.
- Study notes: track the two API modes separately, then follow the stream path `vb2 -> cal_start_streaming() -> cal_ctx_prepare() -> cal_ctx_start() -> subdev_enable_streams()`.

## `sources/bpf-next/drivers/media/platform/ti/cal/cal.c`
- Purpose: CAL core/platform driver. It owns probe/remove, SoC data, global format tables, context preparation, IRQ handling, async subdevice binding, media-device lifecycle, and runtime resume hardware setup.
- Important symbols: `cal_formats` and lookup helpers, SoC-specific `cal_data` tables, context resource management (`cal_reserve_pix_proc`, `cal_ctx_prepare/start/stop`), IRQ path (`cal_irq`, `cal_irq_handle_wdma`, `cal_update_seq_number`), async notifier callbacks, and `cal_probe`/`cal_remove`.
- Dependencies: platform/OF APIs, clocks, regmap/syscon, runtime PM, V4L2 async/media-device APIs, DMA-contig vb2 support, and register definitions in `cal_regs.h`.
- Integration role: connects CAL hardware, CAMERARX PHY subdevices, and per-context video nodes. It allocates contexts, binds remote camera subdevices, builds media links, and drives DMA/interrupt sequencing during capture.
- Risks: DMA state transitions rely on start/end IRQ ordering heuristics, especially for short embedded-data frames; pixel-processor reservation is global and capped at four; `cal_get_remote_frame_desc_entry()` assumes a single frame-desc entry; probe path behavior diverges significantly between legacy and MC mode.
- Study notes: the capture critical path is `cal_probe()` -> context creation -> async bind -> `cal_ctx_v4l2_register()` -> `cal_start_streaming()` in `cal-video.c` -> `cal_ctx_prepare/start()` here -> WDMA IRQ completion loop.

## `sources/bpf-next/drivers/media/platform/ti/cal/cal.h`
- Purpose: shared CAL driver ABI/header for core, video-node, and CAMERARX code. It defines main structs, logging helpers, register accessors, limits, and exported function prototypes.
- Important symbols: `struct cal_dev`, `struct cal_camerarx`, `struct cal_ctx`, `struct cal_dmaqueue`, `struct cal_format_info`, `enum cal_dma_state`, width/height limits, and convenience macros like `cal_dbg`, `ctx_dbg`, `phy_dbg`.
- Dependencies: Linux I/O, locking, waitqueue, V4L2/media/vb2 headers, and bitfield helpers.
- Integration role: establishes the in-memory contract between the platform driver, video-device layer, and PHY code. The DMA queue model here explains how queued/pending/active buffers move across ISR and vb2 callbacks.
- Risks: `CAL_NUM_CSI2_PORTS` is fixed at 2 while contexts allow up to 8, so readers must distinguish PHY count from DMA/context count; `cal_rx_pad_is_source()` uses pad indices directly and assumes the declared source-pad range.
- Study notes: read this first when mapping ownership. `cal_ctx` is the per-video-node state; `cal_camerarx` is the per-PHY state; `cal_dev` owns both.

## `sources/bpf-next/drivers/media/platform/ti/cal/cal_regs.h`
- Purpose: register map and bitfield definitions for CAL, WDMA, CSI2 contexts/PHY, and CAMERRX control-module programming, plus the documented DRA72 pre-ES2 LDO erratum flag.
- Important symbols: offsets such as `CAL_WR_DMA_CTRL()`, `CAL_CSI2_CTX()`, `CAL_CSI2_STATUS()`, `CAL_PIX_PROC()`, IRQ masks, DMA mode/pattern fields, CSI2 context packing/datatype fields, and `DRA72_CAL_PRE_ES2_LDO_DISABLE`.
- Dependencies: generic kernel bit macros (`BIT`, `GENMASK`) and consumers in `cal.c`.
- Integration role: hardware contract for the driver’s programming model. `cal_ctx_*_config()` in `cal.c` writes these fields directly.
- Risks: field encodings are low-level and reused across several code paths; mismatching stride/XSIZE units or datatype/packing fields would silently corrupt captures.
- Study notes: pair this with `cal_ctx_csi2_config()`, `cal_ctx_pix_proc_config()`, and `cal_ctx_wr_dma_config()` to see which fields are actually exercised.

## `sources/bpf-next/drivers/media/platform/ti/davinci/Kconfig`
- Purpose: build-time configuration for DaVinci VPIF capture and display platform drivers.
- Important symbols/configuration: `VIDEO_DAVINCI_VPIF_DISPLAY` and `VIDEO_DAVINCI_VPIF_CAPTURE`; both depend on platform V4L, `VIDEO_DEV`, DaVinci or `COMPILE_TEST`, and `I2C`. Capture also selects `V4L2_FWNODE`; both select `VIDEOBUF2_DMA_CONTIG`.
- Dependencies: kernel Kconfig symbols for architecture, media core, I2C, and vb2.
- Integration role: controls whether `vpif.c`, `vpif_capture.c`, and `vpif_display.c` are compiled and linked.
- Risks: capture/display are separate tristates but both pull in shared `vpif.o`; enabling one without matching platform wiring may still build but not probe usefully.
- Study notes: the Kconfig split mirrors the runtime split into a shared core (`vpif.c`) plus role-specific frontends.

## `sources/bpf-next/drivers/media/platform/ti/davinci/Makefile`
- Purpose: build rules for DaVinci VPIF media drivers.
- Important symbols/configuration: `obj-$(CONFIG_VIDEO_DAVINCI_VPIF_DISPLAY) += vpif.o vpif_display.o` and `obj-$(CONFIG_VIDEO_DAVINCI_VPIF_CAPTURE) += vpif.o vpif_capture.o`.
- Dependencies: Kconfig symbols above.
- Integration role: always includes the shared hardware helper/core file `vpif.o` in either build variant.
- Risks: both capture and display variants compile the same shared core object, so API changes in `vpif.h`/`vpif.c` affect both.
- Study notes: this file makes the codebase organization explicit: shared register/mode programming in `vpif.c`, role-specific V4L2 drivers elsewhere.

## `sources/bpf-next/drivers/media/platform/ti/davinci/vpif.c`
- Purpose: shared VPIF hardware/core driver. It exposes register base/lock globals, the table of supported SD/HD timing presets, mode-programming helpers, and a parent platform driver that optionally spawns child capture/display platform devices on DT systems.
- Important symbols: exported `vpif_base` and `vpif_lock`, timing table `vpif_ch_params`, hardware programming helpers (`vpif_set_mode_info`, `config_vpif_params`, `vpif_set_video_params`, `vpif_set_vbi_display_params`), and `vpif_probe`/`vpif_remove`.
- Dependencies: OF graph parsing, runtime PM, platform-device registration, register helpers from `vpif.h`, and timing constants from V4L2 DV timings.
- Integration role: centralizes low-level channel register programming reused by both capture and display drivers, and bridges modern DT parent-node probing to legacy child `vpif_capture`/`vpif_display` platform drivers.
- Risks: `vpif_probe()` returns early when no endpoint exists after enabling runtime PM and allocating `data`, so the intended lifecycle depends on the non-DT path outside this file; child devices share a static IRQ resource descriptor; the timing table must stay aligned with supported subdevice presets.
- Study notes: read `vpif_set_video_params()` first; both capture and display call it to program per-channel hardware once formats/standards are settled.

## `sources/bpf-next/drivers/media/platform/ti/davinci/vpif.h`
- Purpose: shared VPIF register map, bit definitions, inline register helpers, mode/timing structs, and exported function declarations for capture/display drivers.
- Important symbols: register offsets for all four channels, interrupt/control bit positions, inline helpers such as `enable_channel*()`, `channel*_intr_enable()`, `ch*_set_video_buf_addr*()`, `vpif_intr_status()`, and data structs `vpif_channel_config_params`, `vpif_params`, `vpif_vbi_params`, `vpif_video_params`.
- Dependencies: `vpif_base` and `vpif_lock` globals from `vpif.c`, media `vpif_types.h`, and standard kernel/V4L2 headers.
- Integration role: defines the hardware-facing ABI used everywhere in the DaVinci VPIF subtree.
- Risks: many helpers directly twiddle registers with minimal validation; global `vpif_base` makes all consumers rely on a single mapped instance; several comments and mode semantics are legacy and easy to misread.
- Study notes: the address-setting helpers encode the hardware’s planar/interleaved buffer expectations; pair them with the offset calculators in capture/display code.

## `sources/bpf-next/drivers/media/platform/ti/davinci/vpif_capture.c`
- Purpose: V4L2 capture frontend for DaVinci VPIF input channels. It manages vb2 capture queues, format/standard/DV-timings ioctls, IRQ-driven buffer rotation, subdevice selection, and probe-time notifier/subdevice setup.
- Important symbols: vb2 ops (`vpif_buffer_prepare`, `vpif_start_streaming`, `vpif_stop_streaming`), ISR `vpif_channel_isr`, format logic (`vpif_update_std_info`, `vpif_try_fmt_vid_cap`, `vpif_g_fmt_vid_cap`), input routing (`vpif_set_input`), and async/legacy probe paths (`vpif_async_bound`, `vpif_capture_get_pdata`, `vpif_probe`).
- Dependencies: shared VPIF helpers, `vpif_capture.h` data structures, V4L2 subdev and fwnode APIs, optional I2C-instantiated subdevices, and platform data callbacks such as `setup_input_channel_mode` and `setup_input_path`.
- Integration role: this is the userspace `/dev/video*` capture endpoint layered on top of `vpif.c` low-level programming and external decoder/sensor subdevices.
- Risks: interrupt-driven field handling is fragile in interlaced mode and depends on `field_id` resynchronization; queue logic assumes valid `cur_frm`/`next_frm` once streaming starts; `g_fmt` uses a `pad get_fmt` call with `NULL` state and hard-coded code mappings for only a few media-bus formats; raw Bayer handling is special-cased and bypasses preset-table lookup.
- Study notes: follow `vpif_s_std()`/`vpif_s_dv_timings()` into `vpif_update_std_info()`, then `vpif_start_streaming()` into `vpif_set_video_params()` to understand how userspace choices become register programming.

## `sources/bpf-next/drivers/media/platform/ti/davinci/vpif_capture.h`
- Purpose: per-driver header for VPIF capture state.
- Important symbols: device-count/object constants, `enum vpif_channel_id`, `struct common_obj` for queue/buffer state and offsets, `struct channel_obj` for one capture node, `struct vpif_cap_buffer`, `struct video_obj`, and top-level `struct vpif_device`.
- Dependencies: vb2 DMA-contig, V4L2 device types, and shared VPIF definitions.
- Integration role: establishes the capture driver’s object graph used across probe, ioctls, and ISR paths.
- Risks: `VPIF_NUMBER_OF_OBJECTS` is fixed at 1, so VBI/HBI expansion would require touching several loops/arrays; `common_obj` keeps both queue state and format state, making locking discipline important.
- Study notes: compare `common_obj` here with the display variant; they are similar but not identical in fields and semantics.

## `sources/bpf-next/drivers/media/platform/ti/davinci/vpif_display.c`
- Purpose: V4L2 output frontend for DaVinci VPIF display channels. It handles vb2 output queues, output/standard/DV-timings ioctls, IRQ-driven display buffer retirement, and probe-time subdevice registration.
- Important symbols: vb2 ops (`vpif_start_streaming`, `vpif_stop_streaming`), ISR `vpif_channel_isr`, resolution/offset logic (`vpif_update_resolution`, `vpif_calculate_offsets`), output routing (`vpif_set_output`), and probe/registration path (`vpif_probe_complete`, `vpif_probe`).
- Dependencies: shared VPIF helpers and timing presets, display-specific platform data callbacks such as `set_clock`, V4L2 subdevice APIs, and optional I2C-created encoder/display subdevices.
- Integration role: userspace video-output device layered over the shared VPIF hardware core, programming VPIF channels 2/3 rather than capture channels 0/1.
- Risks: only planar `V4L2_PIX_FMT_YUV422P` is exposed; progressive/interlaced ISR sequencing mirrors capture fragility; probe requires platform data and has no DT notifier path like capture; buffer alignment checks depend on `ISALIGNED()` and precomputed field offsets.
- Study notes: the core hardware programming model is intentionally parallel to capture, but channel numbering and queue completion semantics are output-oriented.

## `sources/bpf-next/drivers/media/platform/ti/davinci/vpif_display.h`
- Purpose: per-driver header for VPIF display state and constants.
- Important symbols: `VPIF_DISPLAY_MAX_DEVICES`, `VPIF_NUMOBJECTS`, `ISALIGNED`, `enum vpif_channel_id`, `struct common_obj`, `struct channel_obj`, `struct vpif_disp_buffer`, and `struct vpif_device`.
- Dependencies: vb2/V4L2 headers plus shared `vpif.h`.
- Integration role: defines display-side queue/state objects consumed by display ioctl, ISR, and probe code.
- Risks: comments note HBI/VBI support is not implemented, and `VPIF_NUMOBJECTS` is pinned to 1 accordingly; output indexing and channel IDs are local abstractions over hardware channels 2/3.
- Study notes: `video_obj.latest_only` exists here but is not exercised in the visible source, so it is a good candidate to verify elsewhere before assuming behavior.

## `sources/bpf-next/drivers/media/platform/ti/j721e-csi2rx/Makefile`
- Purpose: build rule for the TI J721E CSI2RX shim wrapper.
- Important symbols/configuration: `obj-$(CONFIG_VIDEO_TI_J721E_CSI2RX) += j721e-csi2rx.o`.
- Dependencies: a Kconfig symbol not shown in this prompt.
- Integration role: turns the shim wrapper into a single module/object when enabled.
- Risks: none visible beyond the unseen Kconfig dependency.
- Study notes: this subtree is self-contained in the prompt: one make target, one C file.

## `sources/bpf-next/drivers/media/platform/ti/j721e-csi2rx/j721e-csi2rx.c`
- Purpose: V4L2/media-controller capture driver for the TI J721E CSI2RX shim. It binds to a CSI bridge subdevice, exposes one capture node, programs shim registers, and moves frames via DMAengine rather than bespoke ISR logic.
- Important symbols: format table `ti_csi2rx_formats`, shim setup (`ti_csi2rx_setup_shim`), DMA state machine (`struct ti_csi2rx_dma`, `ti_csi2rx_start_dma`, `ti_csi2rx_dma_callback`, `ti_csi2rx_stop_dma`, `ti_csi2rx_drain_dma`), vb2 ops, link validation, async notifier callbacks, and probe/remove helpers.
- Dependencies: DMAengine, Cadence CSI2RX bridge API (`cdns_csi2rx_negotiate_ppc`), media-controller graph APIs, vb2 DMA-contig, V4L2 async notifier, OF child-platform population, and MIPI CSI-2 data-type constants.
- Integration role: acts as the sink video node behind a separate CSI bridge subdevice. It validates upstream pad formats, negotiates pixels-per-clock, configures shim unpacking/packing, and DMA-transfers incoming PSI-L traffic into queued buffers.
- Risks: format support is limited to the static table and intentionally omits many potentially valid formats; restart-after-drop path depends on draining stale PSI-L data and warns partial frames may still occur; `s_stream` errors from the source abort after DMA setup; width is rounded down to PSI-L word boundaries, which may surprise userspace.
- Study notes: this driver is simpler than CAL/VPIF structurally: no custom interrupt handler, one video node, DMAengine completion callbacks instead of per-frame register IRQ decoding.

## `sources/bpf-next/drivers/media/platform/ti/omap/Kconfig`
- Purpose: Kconfig for the OMAP2/3 V4L2 display driver and its VRFB helper selection.
- Important symbols/configuration: hidden bool `VIDEO_OMAP2_VOUT_VRFB` defaults to `y` when `VIDEO_OMAP2_VOUT` and VRFB support are available; visible tristate `VIDEO_OMAP2_VOUT` depends on V4L platform drivers, MMU, OMAP framebuffer constraints, architecture, and `VIDEO_DEV`, and selects `VIDEOBUF2_DMA_CONTIG`.
- Dependencies: MMU, FB_OMAP2, OMAP2/3 or `COMPILE_TEST`, and optionally `OMAP2_VRFB`.
- Integration role: governs whether the `omap-vout` objects in the neighboring Makefile are built.
- Risks: the framebuffer dependency is strict for non-`COMPILE_TEST` builds, so this driver is tightly coupled to older OMAP display infrastructure.
- Study notes: only build metadata is visible here; no OMAP source files were included in this work item.

## `sources/bpf-next/drivers/media/platform/ti/omap/Makefile`
- Purpose: build rules for the OMAP2/3 display driver.
- Important symbols/configuration: base object list `omap-vout-y += omap_vout.o omap_voutlib.o`, optional VRFB object `omap-vout-$(CONFIG_VIDEO_OMAP2_VOUT_VRFB) += omap_vout_vrfb.o`, and final linkage `obj-$(CONFIG_VIDEO_OMAP2_VOUT) += omap-vout.o`.
- Dependencies: the Kconfig symbols above.
- Integration role: packages the OMAP display driver as a composite object with an optional VRFB backend.
- Risks: source implementation details are unavailable in this prompt, so only the composition is visible.
- Study notes: the Makefile shows a classic split between core display logic and an optional VRFB acceleration/helper object.
