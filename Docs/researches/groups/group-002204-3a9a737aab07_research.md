## `sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc-subdev.c`
This is the V4L2 subdevice side of the RZ/V2H IVC block: it exposes sink/source pads, constrains Bayer media-bus formats, mirrors sink geometry to the source pad, and registers the companion video node through `rzv2h_ivc_registered()`. Key symbols are `rzv2h_ivc_formats[]`, `rzv2h_ivc_get_mbus_output_from_input()`, pad ops, and `rzv2h_ivc_link_validate()`; the visible contract is “many raw Bayer sink codes in, fixed 20-bit Bayer out with same order,” with streaming enable/disable intentionally deferred to the video device, so format/link consistency is the main thing to study and a visible risk is that validation checks width/height and code mapping but not deeper timing/colorspace semantics.

## `sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc-video.c`
This file implements the VB2-backed V4L2 video-output node that actually feeds buffers and programs AXI/format registers, using `rzv2h_ivc_formats[]` to map userspace fourccs to CSI-2 raw dtypes and media-bus codes. Important flow is `rzv2h_ivc_buf_queue()` -> `rzv2h_ivc_transfer_buffer()` -> IRQ completion via `rzv2h_ivc_buffer_done()`, plus `rzv2h_ivc_format_configure()` and runtime PM/media-pipeline start-stop; study the two-lock scheme (`buffers.lock`, `spinlock`) and `vvalid_ifp` gating, and note the visible sharp edges that `stop_streaming()` ignores the poll result and `try_fmt` looks up `f->fmt.pix.pixelformat` in an mplane ioctl path, which is worth double-checking.

## `sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc.h`
This header is the local ABI for the RZ/V2H IVC driver: register offsets/bitfields, dimension limits, pad indices, supported format descriptor shape, and the top-level `struct rzv2h_ivc` tying together MMIO, clocks/resets, subdev, video node, buffer state, and format state. The main integration points are the helper prototypes (`rzv2h_ivc_init_vdev()`, `rzv2h_ivc_initialise_subdevice()`, MMIO accessors, buffer transfer hooks); study it first because it explains how the subdev/video split shares state and which registers the `.c` files are programming.

## `sources/bpf-next/drivers/media/platform/renesas/sh_vou.c`
This is an older monolithic SuperH VOU output driver: platform-device probe, legacy I2C encoder subdev hookup, VB2 output queue, geometry/scaling selection, IRQ-driven buffer cycling, and TV-standard/output selection all live in one file. Important symbols are the raw register helpers, `vou_fmt[]`, scaling tables, `sh_vou_set_fmt_vid_out()`, `sh_vou_s_selection()`, and `sh_vou_isr()`; dependencies are classic V4L2/video-output plus platform data (`struct sh_vou_pdata`), and visible risks include hardcoded `MEDIA_BUS_FMT_YUYV8_2X8` assumptions, static ISR debug counters shared across instances, and a strong dependence on the external subdev honoring `set_fmt`/`set_selection`.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/Makefile`
This makefile just assembles the VSP1 driver from entity, pipeline, display-list, DRM, video, and block-specific units into `vsp1.o` when `CONFIG_VIDEO_RENESAS_VSP1` is enabled. For study, it is the quickest manifest of the subsystem’s decomposition and feature surface.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1.h`
This is the central VSP1 device header: it defines feature bits, per-SoC capability description in `struct vsp1_device_info`, the runtime device object `struct vsp1_device`, and the basic MMIO helpers `vsp1_read()`/`vsp1_write()`. Integration-wise it is the hub between probe/PM, entity creation, DRM/UAPI mode selection, and hardware feature gating; the key study note is that `info->uapi` switches the whole driver between a userspace media-graph model and an internally managed display pipeline.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_brx.c`
This implements the blend/ROP units (BRU/BRS): V4L2 subdev format/compose handling on multiple sink pads and stream-time programming of BRU/BRS blend, routing, background color, and premultiplied-alpha behavior into display lists. Important pieces are `brx_try_format()`, `brx_set_selection()`, `brx_configure_stream()`, and the `V4L2_CID_BG_COLOR` control; the integration role is “multi-input compositor in a VSP1 pipeline,” and a visible limitation is that blending policy is mostly hardcoded with only background color exposed.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_brx.h`
This header defines `struct vsp1_brx`, its per-input RPF attachments, base register offset, control handler, and `to_brx()` helper. It is lightweight but important because other files, especially DRM pipeline setup, mutate `inputs[]` to describe live composition topology.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_clu.c`
This file implements the cubic LUT block as a subdevice plus custom controls, using a preallocated display-list body pool to stage large LUT table uploads and a per-frame hook to splice pending table updates into the next submitted display list. Key symbols are `V4L2_CID_VSP1_CLU_TABLE`, `V4L2_CID_VSP1_CLU_MODE`, `clu_set_table()`, `clu_configure_stream()`, and `clu_configure_frame()`; integration depends on `vsp1_dl_*`, and a visible risk is that `clu_s_ctrl()` ignores the return value from `clu_set_table()`, so allocation failures are not propagated to control callers.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_clu.h`
This header carries CLU state: inherited `vsp1_entity`, control handler, `yuv_mode`, spinlock-protected pending `struct vsp1_dl_body *clu`, and the body pool. The main study point is that CLU table changes are not written directly to registers; they are queued as DL bodies and consumed later by the pipeline.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_dl.c`
This is the display-list engine for VSP1: it allocates DMA-backed bodies and headers, supports optional extended commands, manages free/active/queued/pending lists, and commits updates differently for continuous DRM-style pipelines versus single-shot mem2mem/VSPX use. Important symbols are the pool types, `vsp1_dl_list_commit()`, `vsp1_dlm_irq_frame_end()`, and `vsp1_dlm_create()`; it is central integration glue for most entities, and the main risk/study area is queue-state correctness under races, especially the “drop older pending DL unless internally awaited” behavior in continuous mode.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_dl.h`
This header exposes the DL manager/body/list API and the frame-end flags used by both core and DRM code, plus the externally visible `struct vsp1_dl_ext_cmd`. It is the contract to read alongside `vsp1_dl.c` when tracing how entities contribute register writes to a frame submission.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_drm.c`
This file is the internal DRM/KMS-facing API: it exports DU helpers, builds display pipelines from RPFs/BRU/BRS/UIF/WPF/LIF, applies atomic input/output/writeback state, and emits display lists for runtime reconfiguration. Key paths are `vsp1_du_pipeline_setup_rpf()`, `vsp1_du_pipeline_setup_brx()`, `vsp1_du_pipeline_configure()`, `vsp1_du_setup_lif()`, and `vsp1_du_atomic_*`; dependencies are heavy on `vsp1_pipe`, `vsp1_rwpf`, `vsp1_dl`, and entity pad ops, and visible risks include ignored return from `vsp1_du_pipeline_setup_inputs()` in `atomic_flush()` and the BRx handoff timeout path that only warns before continuing.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_drm.h`
This header defines the DRM-side runtime state: `struct vsp1_drm_pipeline` wraps a `vsp1_pipeline` plus output dimensions, BRx-release synchronization, UIF/CRC state, and DU completion callback, while `struct vsp1_drm` owns the per-input crop/compose/zpos/colorspace cache. Study it to understand what atomic update state persists outside the generic entity layer.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_drv.c`
This is the top-level VSP1 platform driver: probe/remove, IP-version matching, IRQ handling, PM/runtime-PM, device reset/init, entity creation, and choosing between UAPI media-graph mode versus internal DRM/VSPX mode. Important symbols are `vsp1_device_infos[]`, `vsp1_create_entities()`, `vsp1_device_init()`, `vsp1_irq_handler()`, and the PM ops; the main integration role is orchestration, and the key study note is that feature flags and `uapi` completely shape which entities exist and how the subsystem is exposed.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_entity.c`
This file provides the common subdevice/entity substrate: route programming, shared pad-format helpers, link setup policy, state access, color-space normalization, remote-pad traversal, and entity init/destroy. Important functions are `vsp1_entity_route_setup()`, `vsp1_subdev_*`, `vsp1_entity_link_setup()`, and `vsp1_entity_init()`; it is the base layer every entity depends on, and a visible maintenance risk is the explicit use of internal V4L2 state allocation (`__v4l2_subdev_state_alloc()`), which the file itself marks as FIXME.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_entity.h`
This header defines the generic entity model: entity types, routing metadata, operation callbacks, and `struct vsp1_entity` with pads, links, active state, and pipeline membership. It is the key schema for reading any VSP1 block implementation because almost every `.c` file fills in these fields and callbacks.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hgo.c`
This implements the 1D histogram generator: subdevice/statistics-video creation via the shared histogram API, stream-time setup of crop/downscale/max-RGB/bin-count parameters, and frame-end readout of histogram data into queued metadata buffers. Important symbols are `vsp1_hgo_frame_end()`, `V4L2_CID_VSP1_HGO_MAX_RGB`, `V4L2_CID_VSP1_HGO_NUM_BINS`, and `hgo_configure_stream()`; the main study note is that gen>=3 adds 256-bin mode while older gens stay at 64 bins.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hgo.h`
This header extends the generic histogram wrapper with HGO-specific controls and cached runtime settings (`max_rgb`, `num_bins`). It mainly matters when tracing how control values sampled at stream configuration influence frame-end buffer layout.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hgt.c`
This is the 2D histogram generator counterpart: it validates a custom 12-byte hue-area control, configures crop/downscale/hue buckets at stream start, and dumps 6x32 histogram cells plus max/min/sum metadata on frame end. Key functions are `hgt_hue_areas_try_ctrl()`, `hgt_configure_stream()`, and `vsp1_hgt_frame_end()`; the visible risk is mostly usability/validation complexity, as hardware ordering constraints are enforced manually in the control callback.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hgt.h`
This header defines the HGT wrapper state and the `HGT_NUM_HUE_AREAS` constant. It is small but useful because the control payload shape is not obvious from the `.c` file alone.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_histo.c`
This file is the generic histogram framework used by HGO/HGT: it provides the meta-capture VB2 queue, IRQ-side buffer handoff, histogram subdevice pad ops for crop/compose/downscale, and video-node registration. Important pieces are `vsp1_histogram_buffer_get()/complete()`, `histo_set_selection()`, `histo_set_format()`, and `vsp1_histogram_init()`; integration bridges entity-side histogram hardware with a metadata video node, and the main study area is IRQ/queue synchronization via `irqqueue`, `readout`, and `wait_queue`.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_histo.h`
This header defines the shared histogram object, buffer wrapper, pad indices, and public helper prototypes. It is the abstraction boundary that lets HGO/HGT reuse one queue/video implementation while supplying different frame-end readers.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hsit.c`
This implements the HSI/HST color transform blocks, which are modeled as two fixed-direction entities between `ARGB8888` and `AHSV8888`; the only real runtime hardware programming is enabling the matching block in `hsit_configure_stream()`. Important symbols are `hsit_enum_mbus_code()`, `hsit_set_format()`, and the `inverse` flag; the design is intentionally rigid, so the main study note is that pad format codes are determined by entity direction, not user choice.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_hsit.h`
This header defines the minimal HSIT state: inherited entity plus `inverse`, and the sink/source pad indices. It mainly exists so creation and format logic can share one implementation for HSI and HST.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_iif.c`
This is the new IIF (ISP Interface) entity: a very thin subdevice that advertises grayscale/metadata sink formats and only writes `VI6_IIF_CTRL` at stream configuration. Integration is via `VSP1_HAS_IIF` and VSPX single-shot pipelines, and the biggest visible risk is pad semantics: the entity is created with 3 pads but uses generic 1-source-last helpers while the header names pad 2 as `VSPX_IIF_SINK_PAD_CONFIG`, so source/sink indexing deserves close verification.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_iif.h`
This header defines the tiny IIF wrapper and two pad index macros, including the notable `VSPX_IIF_SINK_PAD_CONFIG` constant. It is important mostly because it highlights the pad-role ambiguity seen against the generic `vsp1_entity_init()` source-pad convention.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_lif.c`
This file implements the LCD Interface block used on display pipelines: it exposes simple pass-through pad ops and computes model-dependent LIF thresholds/attributes in `lif_configure_stream()`. Important configuration is `VI6_LIF_CSBTH`, `VI6_LIF_CTRL`, optional `VI6_LIF_LBA`, and version/feature checks like `VSP1_HAS_NON_ZERO_LBA`; the visible study risk is that `VI6_LIF_CTRL_CFMT` is selected with `format->code == 0`, which is opaque given the declared mbus codes and should be traced carefully.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_lif.h`
This header defines the minimal LIF entity wrapper and pad constants. It is mostly a type anchor for DRM pipeline construction.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_lut.c`
This implements the 1D LUT block, closely mirroring CLU but with a 256-entry table written into a DL body and injected per frame through `lut_configure_frame()`. Key symbols are `V4L2_CID_VSP1_LUT_TABLE`, `lut_set_table()`, the body pool, and `VI6_LUT_CTRL`; integration depends on the display-list machinery, and the same visible risk as CLU applies: `lut_s_ctrl()` ignores the return value of `lut_set_table()`.

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_lut.h`
This header stores LUT runtime state: control handler, spinlock, pending DL body pointer, and pool. The important study note is that LUT updates are deferred state, not immediate register writes, which matters when reasoning about when userspace control changes take effect.
