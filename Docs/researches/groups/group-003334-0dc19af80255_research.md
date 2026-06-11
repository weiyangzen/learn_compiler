## `sources/bpf-next/drivers/staging/media/imx/imx-media-capture.c`
- Purpose: generic V4L2 capture video-node wrapper for an upstream i.MX media subdevice; exposes either MC-centric or legacy pre-MC ioctls and owns the `vb2` queue for capture buffers.
- Key symbols: `struct capture_priv` ties `imx_media_video_dev`, source subdev/pad, queue state, inherited controls, and `legacy_api`; `capture_ioctl_ops` vs `capture_legacy_ioctl_ops`; exported helpers `imx_media_capture_device_next_buf()` and `imx_media_capture_device_error()`.
- Format handling: `capture_find_format()`, `__capture_try_fmt()`, and `__capture_legacy_try_fmt()` map media-bus/IPU formats into userspace pixel formats, normalize interlaced field values, and derive `compose` from source dimensions. `capture_validate_fmt()` re-checks source mbus size/colorspace compatibility before stream start.
- Buffering/streaming: `capture_queue_setup()` enforces one-plane buffers and a 64 MiB per-queue cap; queue list `ready_q` is producer/consumer glue between this node and downstream hardware drivers. Start/stop streaming delegates to `imx_media_pipeline_set_stream()` and returns/poisons queued buffers on failure/teardown.
- Dependencies/integration: depends heavily on `imx-media-utils` format tables, `vb2_dma_contig`, V4L2 core, and media-controller graph setup. CSI and other capture-producing subdevices call the exported buffer/error helpers from IRQ/timer paths.
- Risks/study notes: MC and legacy paths differ materially in frame-size/frame-interval/control behavior, so regressions can hide in only one API. `capture_enum_framesizes()` uses placeholder unconstrained ranges in MC mode, and format validity is deferred until stream-on, so graph reconfiguration races are a likely area to inspect.

## `sources/bpf-next/drivers/staging/media/imx/imx-media-csc-scaler.c`
- Purpose: mem2mem V4L2 device around IPUv3 image-convert hardware, providing colorspace conversion, scaling, rotation, and flips through `v4l2_m2m`.
- Key symbols: `struct ipu_csc_scaler_ctx` stores per-open-instance queue formats, control handler, rotation state, sequence counter, and prepared `ipu_image_convert_ctx`; `device_run()` queues one conversion job, `ipu_ic_pp_complete()` finishes it.
- Format/control model: source/destination queue state lives in `ipu_csc_scaler_q_data`; `ipu_csc_scaler_try_fmt()` calls `ipu_image_convert_adjust()` to let IPU constraints rewrite formats. `V4L2_CID_ROTATE`, `HFLIP`, `VFLIP` are translated by `ipu_degrees_to_rot_mode()` and may require format dimension swaps.
- Buffering/streaming: `v4l2_m2m` owns both queues; `ipu_csc_scaler_start_streaming()` only prepares the conversion context once both queues stream. On prepare failure it flushes queued buffers back as `QUEUED`, while runtime job failures complete buffers as `ERROR`.
- Dependencies/integration: consumes `imx_media_enum_pixel_formats()` for user-visible formats and the IPU image-convert API for actual hardware setup/queueing. Registered by `imx-media-dev.c` as a standalone `/dev/video*` mem2mem node.
- Risks/study notes: `ipu_image_from_q_data()` appears to set `ycbcr_enc` twice, with the second branch likely meant for `quantization`; that is worth verifying. Rotation control changes can implicitly rewrite queue formats and return `-EBUSY` if either queue already owns buffers, so user-visible behavior hinges on queue lifecycle.

## `sources/bpf-next/drivers/staging/media/imx/imx-media-csi.c`
- Purpose: IPU CSI subdevice implementing format negotiation, crop/compose/downscale, frame skipping, and the direct CSI-to-memory capture path via SMFC/IDMAC.
- Key symbols: `struct csi_priv` carries pad formats, crop/compose rectangles, frame intervals, skip descriptor, active capture buffers, FIM, source/sink routing, CSI/SMFC/IDMAC handles, IRQ/timer state, and stream refcount.
- Capture path: `csi_idmac_start()` allocates an underrun DMA buffer, acquires SMFC/IDMAC resources, programs CPMEM via `csi_idmac_setup_channel()`, installs EOF/NFB4EOF IRQs, and starts a timeout timer. EOF IRQ advances double-buffered capture, timestamps/dones the completed vb2 buffer, and arms the next buffer from `imx_media_capture_device_next_buf()`.
- Negotiation/routing: `requires_passthrough()` decides whether CSI output stays in generic/raw bus format or is converted to IPU YUV/RGB formats. `csi_link_setup()` selects source subdev and whether output is to a video node (`IDMAC`) or downstream subdev (`VDIC`/`IC`). `csi_set_selection()` constrains crop and 1:1 vs 1:2 compose scaling.
- Dependencies/integration: bridges upstream sensor/CSI2/mux entities to either the capture video node created in `csi_registered()` or downstream internal IPU subdevices. Uses `imx_media_pipeline_subdev()`, FIM helpers, media-controller links, and low-level IPU CSI/SMFC/IDMAC APIs.
- Risks/study notes: a lot of correctness depends on IRQ/timer/stream-stop ordering; comments explicitly note hard hangs if CSI disable happens after IDMAC shutdown. BT.656/interlaced handling has several special cases, and frame skipping uses approximate pattern selection rather than arbitrary rational rates.

## `sources/bpf-next/drivers/staging/media/imx/imx-media-dev-common.c`
- Purpose: common media-device glue shared across i.MX variants: async completion, automatic CSI2 link creation, per-pad reachable-video-device lists, control inheritance, and event fanout.
- Key symbols: `imx_media_create_csi2_links()` patches missing links from the CSI-2 receiver after all async subdevs bind; `imx_media_create_pad_vdev_lists()` builds reverse reachability from source pads to registered video nodes.
- Control/event plumbing: `imx_media_link_notify()` resets inherited control handlers before disabling links and repopulates them after enabling links by recursively walking upstream with `imx_media_inherit_controls()`. `imx_media_notify()` forwards subdev events to every reachable video device on each pad list.
- Dependencies/integration: depends on `sd->host_priv` carrying per-pad `list_head` arrays, populated by this file and consumed by event/control logic. `imx_media_probe_complete()` is the common end of async enumeration before media-device registration.
- Risks/study notes: pad-vdev reachability is recursive over graph links and assumes source-pad lists exist for every subdevice; a missing `host_priv` only warns and silently skips control/event propagation. Link notification behavior is central to dynamic graph reconfiguration and worth tracing with actual link state changes.

## `sources/bpf-next/drivers/staging/media/imx/imx-media-dev.c`
- Purpose: top-level i.MX5/6 media controller platform driver that creates `imx_media_dev`, discovers OF-described CSI subdevices, registers async notifiers, and adds the mem2mem CSC/scaler node after graph completion.
- Key symbols: `imx_media_subdev_bound()` registers IPU-internal synchronous subdevices when a CSI subdevice binds; `imx6_media_probe_complete()` chains into the common completion path then creates/registers `m2m_vdev`.
- Dependencies/integration: uses `imx_media_dev_init()`, `imx_media_add_of_subdevs()`, `imx_media_dev_notifier_register()`, `imx_media_register_ipu_internal_subdevs()`, and CSC/scaler init/register helpers. Removal unwinds notifier, internal subdevices, media device, and optional mem2mem node.
- Configuration role: matches DT compatible `"fsl,imx-capture-subsystem"` and names the platform driver `imx-media`.
- Risks/study notes: the mem2mem scaler is only instantiated after async graph completion, so initialization order matters. Cleanup does not explicitly call a scaler “remove” helper, relying on unregister/release paths.

## `sources/bpf-next/drivers/staging/media/imx/imx-media-fim.c`
- Purpose: frame interval monitor utility attached to a subdevice; averages frame timing error and emits `V4L2_EVENT_IMX_FRAME_INTERVAL_ERROR` when deviation exceeds configured tolerance.
- Key symbols: `struct imx_media_fim` stores clustered V4L2 controls, current thresholds, averaging/skip counters, nominal frame interval in microseconds, and stream state. `frame_interval_monitor()` is the main averaging/error detector.
- Control model: controls cover enable, average window, skip count, min/max tolerance, and optional input-capture settings. `reset_fim()` snapshots either `cur` or pending control values, normalizes them, and resets counters.
- Streaming integration: `imx_media_fim_set_stream()` resets state and updates the nominal interval at stream-on; `imx_media_fim_eof_monitor()` feeds EOF timestamps unless input-capture mode is enabled. `imx_media_fim_add_controls()` merges FIM controls into an owning subdevice handler.
- Dependencies/integration: CSI uses it to expose controls and to monitor capture cadence from EOF IRQs. Event delivery is via `v4l2_subdev_notify_event()`, then forwarded to video nodes by common media-device code.
- Risks/study notes: the visible code only supports EOF-based measurement; input-capture support is partially modeled by controls/state but no capture-event producer is shown here. Tolerance-max disables itself when `<= tolerance_min`, which changes semantics silently.

## `sources/bpf-next/drivers/staging/media/imx/imx-media-internal-sd.c`
- Purpose: declarative registry for IPU-internal subdevices and their static media links, plus synchronous register/unregister orchestration once a CSI subdevice appears.
- Key symbols: `int_subdev[]` is the core table, mapping group IDs, optional register/unregister callbacks, and source-pad link topology for CSI, VDIC, PRP, PRPENC, and PRPVF blocks.
- Registration flow: `imx_media_register_ipu_internal_subdevs()` discovers the IPU from the bound CSI, registers missing synchronous subdevices for that IPU, then calls `create_ipu_internal_links()` to materialize all predefined pad links.
- Dependencies/integration: relies on external helpers `imx_media_vdic_register()` and `imx_media_ic_register()` plus `imxmd->sync_sd[ipu_id][slot]` storage in `struct imx_media_dev`. CSI subdevices themselves are treated as already registered.
- Risks/study notes: topology is hard-coded and assumes at most two IPUs plus fixed pad indices. Error unwind unregisters only subdevices that expose `sync_unregister`, so CSI nodes remain owned elsewhere by design.

## `sources/bpf-next/drivers/staging/media/imx/imx-media-of.c`
- Purpose: minimal OF parser that seeds the async notifier with CSI subdevice fwnodes referenced from the media root node’s `"ports"` phandle list.
- Key symbols: `imx_media_of_add_csi()` validates availability and calls `v4l2_async_nf_add_fwnode()`; `imx_media_add_of_subdevs()` iterates phandle entries until exhaustion.
- Dependencies/integration: consumed by the top-level `imx-media` probe before notifier registration. The parser does not instantiate devices; it only tells V4L2 async code which subdevices to wait for.
- Risks/study notes: only `"ports"` phandles are considered, so DT wiring must match that expectation. `-ENODEV` and `-EEXIST` are treated as non-fatal skips, which can hide duplicate or disabled entries during bring-up.

## `sources/bpf-next/drivers/staging/media/imx/imx-media-utils.c`
- Purpose: shared format table and helper layer for all i.MX media blocks: FourCC/mbus lookup, enumeration, colorimetry normalization, mbus-to-pix conversion, DMA buffer helpers, graph traversal, and pipeline stream control.
- Key symbols: `pixel_formats[]` defines supported YUV/RGB/raw/bayer formats plus IPU-internal-only variants; lookup/enumeration helpers are `imx_media_find_*` and `imx_media_enum_*`.
- Format logic: `imx_media_init_mbus_fmt()` fills default mbus format/colorimetry; `imx_media_try_colorimetry()` sanitizes colorspace/xfer/ycbcr/quantization; `imx_media_mbus_fmt_to_pix_fmt()` applies alignment and computes `bytesperline`/`sizeimage`.
- Graph/pipeline helpers: `imx_media_pipeline_pad()` and `imx_media_pipeline_subdev()` recursively walk enabled graph edges; `imx_media_pipeline_set_stream()` wraps `__media_pipeline_start/stop` around a subdevice `s_stream` call.
- Other utilities: coherent DMA scratch-buffer alloc/free; `imx_media_grp_id_to_sd_name()` names internal subdevices; `imx_media_add_video_device()` appends to the master vdev list.
- Risks/study notes: `pixel_formats[]` contains duplicate `V4L2_PIX_FMT_XRGB32` entries, one flagged `ipufmt`; callers must pass the right selection mask to disambiguate. Alignment in `imx_media_mbus_fmt_to_pix_fmt()` directly affects buffer sizes and burst constraints across capture paths.

## `sources/bpf-next/drivers/staging/media/imx/imx-media-vdic.c`
- Purpose: VDIC deinterlacer subdevice supporting two pipelines: direct CSI->VDIC high-motion path and indirect memory-fed three-field path using IDMAC channels.
- Key symbols: `struct vdic_priv` tracks active input pad, IPU VDI/IDMAC resources, current buffers for indirect mode, sink/source routing, pad formats, frame intervals, optional input video node, and motion control. `struct vdic_pipeline_ops` abstracts direct vs indirect setup/start/stop.
- Streaming model: `vdic_start()` acquires VDI/IDMAC resources, configures VDI geometry/motion, selects direct or indirect ops, and enables the block; `vdic_stop()` reverses that. Direct mode links CSI FSU channels and requires `HIGH_MOTION`; indirect mode programs three VDIC input channels.
- Negotiation/control: only YUV IPU formats are exposed. Sink pads require interlaced input; source pad always outputs progressive. `V4L2_CID_DEINTERLACING_MODE` is the sole control and is immutable while streaming.
- Dependencies/integration: registered as an internal synchronous subdevice and linked between CSI and PRP. The IDMAC sink path expects an associated `imx_media_video_dev *vdev`, but this file only references it; setup of that video node is outside the visible snippet.
- Risks/study notes: indirect-path buffer management is only partially visible here; current/previous input buffer fields are prepared but not consumed in this file fragment. Direct-pipeline validity is enforced in `vdic_link_validate()`, so graph link choice alters allowed control values.

## `sources/bpf-next/drivers/staging/media/imx/imx-media.h`
- Purpose: shared ABI/header for the i.MX media staging drivers, defining core structs, pad indices, group IDs, helper prototypes, and small inline adapters.
- Important definitions: pad enums for CSI/VDIC/PRP/PRPENCVF; `IMX_MEDIA_EOF_TIMEOUT`; `struct imx_media_pixfmt`, `imx_media_buffer`, `imx_media_video_dev`, `imx_media_dma_buf`, and the central `struct imx_media_dev`.
- Integration role: exposes the exported helper surface between modules, including capture/video-node registration, FIM hooks, OF discovery, internal-subdevice registration, CSC scaler lifecycle, graph traversal, and stream control.
- Configuration semantics: `enum imx_pixfmt_sel` encodes YUV/RGB/BAYER/IPU lookup filters; group-ID bit assignments drive topology naming, subdevice classification, and internal-link wiring.
- Study notes/risk: this header is the map for cross-file ownership. `imx_media_dev` contains both async-discovered and synchronously-created subdevices, which is the core architectural split to keep in mind when tracing initialization or teardown.

## `sources/bpf-next/drivers/staging/media/imx/imx6-mipi-csi2.c`
- Purpose: i.MX6 MIPI CSI-2 receiver subdevice with one sink pad and four virtual-channel source pads, plus D-PHY bring-up and CSI2IPU gasket programming.
- Key symbols: `struct csi2_dev` tracks clocks, register base, async-bound remote sensor pad, lane count, stream refcount, and which output pads are linked. Register helpers include `csi2_enable()`, `csi2_set_lanes()`, and `dw_mipi_csi2_phy_write()`.
- Startup sequence: `csi2_start()` follows the documented D-PHY/CSI2 bring-up order: enable pixel clock, init gasket and D-PHY tuning from `V4L2_CID_LINK_FREQ`, determine active lane count from remote mbus config, deassert resets, wait for LP-11, start upstream stream, and wait for active clock lane.
- Graph/format behavior: `csi2_link_setup()` allows one upstream source and tracks enable state for each VC output pad. `csi2_set_fmt()` mirrors the single active input format to all output pads and refuses changes while streaming.
- Dependencies/integration: async-registers against the remote sensor endpoint; common i.MX media code later links this CSI2 receiver to CSI or CSI mux entities. Uses three clocks (`ref`, `dphy`, `pix`) and direct MMIO register programming.
- Risks/study notes: the driver tolerates LP-11 timeout with warnings rather than failing, explicitly hinting at upstream sensor-driver bugs. There is no visible data-type routing per output VC beyond mirrored pads; study actual link topology together with CSI mux code if channel routing matters.

## `sources/bpf-next/drivers/staging/media/ipu3/Kconfig`
- Purpose: build-time config entry for the Intel IPU3 ImgU staging driver, unrelated to the i.MX code except by repository proximity.
- Important configuration: `config VIDEO_IPU3_IMGU` is `tristate`, depends on `PCI`, `VIDEO_DEV`, and `X86`, and selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `IOMMU_IOVA`, and `VIDEOBUF2_DMA_SG`.
- Integration role: gates compilation of the `ipu3-imgu` module and ensures required media/VB2/IOMMU infrastructure is enabled.
- Risks/study notes: no runtime behavior is visible here; the main thing to track is that this driver is x86- and PCI-only, so it is orthogonal to the ARM/i.MX media stack in this group.

## `sources/bpf-next/drivers/staging/media/ipu3/Makefile`
- Purpose: object list and final module assembly for the IPU3 ImgU staging driver.
- Important symbols/config: `ipu3-imgu-objs` aggregates `ipu3-mmu.o`, DMA mapping, firmware/CSS support, params, V4L2 glue, and top-level `ipu3.o`; `obj-$(CONFIG_VIDEO_IPU3_IMGU)` emits the `ipu3-imgu` module when enabled.
- Integration role: shows that the IPU3 driver is linked as one composite module with CSS, MMU, and V4L2 layers built together.
- Study notes/risk: useful as a component inventory only; implementation and ABI details for those object files are outside the provided subset.
