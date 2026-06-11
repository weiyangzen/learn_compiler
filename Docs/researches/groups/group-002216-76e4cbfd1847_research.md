## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-v4l2.c`
- Purpose: V4L2 mem2mem front-end and platform glue for the ST HVA encoder. It exposes `/dev/video*`, manages per-file encode contexts, validates V4L2 formats/controls, queues vb2 buffers, and hands work to codec-specific `struct hva_enc` backends.
- Important symbols: `hva_encoders[]` hard-wires two encoder backends (`nv12h264enc`, `nv21h264enc`). `set_default_params()` seeds default NV12/H.264 state. `hva_try_fmt_*` and `hva_s_fmt_*` enforce resolution and alignment rules. `hva_ctrls_setup()` installs H.264-oriented controls. `hva_run_work()` is the actual encode worker dispatched from `hva_device_run()`.
- Dependencies: heavy use of V4L2 m2m/vb2 APIs, DMA-contig memory, V4L2 control framework, and hardware/codec hooks from `hva.h` and `hva-hw.h`. Power management delegates to `hva_hw_runtime_suspend/resume`; probe/remove delegate to `hva_hw_probe/remove`.
- Integration role: sits between userspace V4L2 ioctls and encoder implementations. It registers supported formats from encoder descriptors, opens the selected encoder when both queues start, and keeps a device-level instance registry/workqueue.
- Risks: queue start/stop ordering is subtle; encoder open/close depends on both output and capture queues reaching the right state. `hva_qbuf()` trusts capture `bytesused` as header payload metadata. Buffer preparation caches physical/virtual addresses once, so later format changes rely on vb2 busy checks being correct. Error paths increment counters and requeue buffers, but partial state cleanup is nontrivial.
- Study notes: the useful execution path is `open -> set_default_params -> S_FMT/controls -> start_streaming -> hva_open_encoder -> queue_work -> hva_run_work`. Also note the separate width/height alignment model: userspace-visible frame size can differ from `aligned_width/aligned_height`.

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva.h`
- Purpose: central ABI for the HVA driver family. Defines per-frame/per-stream metadata, per-instance context, per-device state, encoder backend interface, and debugfs hooks.
- Important symbols: `struct hva_ctx` is the runtime center of the driver and carries V4L2 FH, controls, stream/frame formats, current encoder, counters, and locking. `struct hva_dev` owns global V4L2/m2m state, hardware resources, encoder registry, and instance table. `struct hva_enc` defines the codec backend contract (`open`, `close`, `encode`).
- Dependencies: V4L2 core, control framework, vb2/v4l2 buffer types, mem2mem framework, Linux DMA types, and optional debugfs.
- Integration role: shared contract between `hva-v4l2.c`, hardware support, and encoder-specific implementation files. External encoder objects `nv12h264enc`/`nv21h264enc` are declared here.
- Risks: many fields are mutated across ioctl, worker, and interrupt/power-management-adjacent paths; correctness depends on consistent locking by callers. `HVA_MAX_*` limits are compile-time fixed and shape registration/instance behavior.
- Study notes: read `hva_ctx` and `hva_dev` first; they explain most of the data flow in `hva-v4l2.c`. The `flags` bits (`HVA_FLAG_STREAMINFO`, `HVA_FLAG_FRAMEINFO`) gate several format decisions.

## `sources/bpf-next/drivers/media/platform/st/stm32/Kconfig`
- Purpose: build-time configuration for STM32 media platform drivers in this subtree.
- Important symbols/configuration: `VIDEO_STM32_CSI`, `VIDEO_STM32_DCMI`, `VIDEO_STM32_DCMIPP`, and `VIDEO_STM32_DMA2D` are separate tristates. Dependencies distinguish platform capture drivers from mem2mem (`V4L_PLATFORM_DRIVERS` vs `V4L_MEM2MEM_DRIVERS`).
- Dependencies: selects required framework pieces such as `MEDIA_CONTROLLER`, `V4L2_FWNODE`, `VIDEOBUF2_DMA_CONTIG`, `VIDEO_V4L2_SUBDEV_API`, and `V4L2_MEM2MEM_DEV`.
- Integration role: determines which objects the Makefiles below compile and which framework helpers are guaranteed available.
- Risks: missing selects would break runtime assumptions in the source, especially vb2 DMA-contig and mem2mem helpers. `COMPILE_TEST` broadens build coverage but not runtime validation.
- Study notes: DCMIPP and CSI are newer media-controller/subdev style pieces; DMA2D is mem2mem; DCMI is classic capture with async-subdev graphing.

## `sources/bpf-next/drivers/media/platform/st/stm32/Makefile`
- Purpose: object assembly for STM32 media platform drivers.
- Important symbols/configuration: `obj-$(CONFIG_VIDEO_STM32_...)` lines map Kconfig symbols to built modules. `stm32-dma2d-objs` groups the DMA2D core and hardware register layer.
- Dependencies: directly tied to the Kconfig symbols above and to the `stm32-dcmipp/` subdirectory Makefile.
- Integration role: wires source files into final kernel objects/modules: `stm32-csi`, `stm32-dcmi`, `stm32-dcmipp`, and `stm32-dma2d`.
- Risks: very low at runtime, but object grouping matters for symbol visibility and module naming.
- Study notes: useful for quickly locating subsystem boundaries: DMA2D is only two C files here; DCMIPP is split into a dedicated subdirectory.

## `sources/bpf-next/drivers/media/platform/st/stm32/dma2d/dma2d-hw.c`
- Purpose: thin register-programming layer for STM32 DMA2D hardware.
- Important symbols: `dma2d_start`, `dma2d_get_int`, `dma2d_clear_int`, `dma2d_config_common`, `dma2d_config_out`, `dma2d_config_fg`, `dma2d_config_bg`. Helpers `reg_read/write/update_bits` centralize relaxed MMIO access.
- Dependencies: register offsets and bitfields from `dma2d-regs.h`; device/frame structures from `dma2d.h`.
- Integration role: called by `dma2d.c`’s mem2mem engine to program operation mode, source/destination addresses, pixel format conversion, alpha/color fields, and interrupt enables.
- Risks: bitfield programming is intentionally low-level; callers must supply consistent `frm->fmt->cmode`, `line_offset`, and alpha state. Some masks use caller-shifted values directly, so bad inputs can silently program wrong fields.
- Study notes: this file is mechanical; pair it with `device_run()` in `dma2d.c` to see the full transaction setup order.

## `sources/bpf-next/drivers/media/platform/st/stm32/dma2d/dma2d-regs.h`
- Purpose: DMA2D register map, bit masks, and a few hardware limits/defaults.
- Important symbols/configuration: control/status register offsets (`DMA2D_CR_REG`, `DMA2D_ISR_REG`, etc.), interrupt flags, pixel-format-control masks, `MAX_WIDTH/MAX_HEIGHT`, default frame size constants, and a small subset of color mode values.
- Dependencies: used by both `dma2d-hw.c` and `dma2d.c`.
- Integration role: forms the hardware-facing ABI for the DMA2D driver’s MMIO operations.
- Risks: numeric constants must match the IP exactly; mistakes here corrupt all higher-level logic. Only a subset of cmode values is declared, so supported formats are intentionally narrow.
- Study notes: `NLR`, `FG/BG/OUT PFCCR`, and interrupt bits are the key register groups to understand.

## `sources/bpf-next/drivers/media/platform/st/stm32/dma2d/dma2d.c`
- Purpose: full V4L2 mem2mem driver for STM32 DMA2D, supporting memory copy, fill, and pixel format conversion operations.
- Important symbols: `formats[]` is the supported userspace format table. `dma2d_ctx` state is configured via `vidioc_try_fmt/s_fmt`, `dma2d_s_ctrl`, and `dma2d_setup_ctrls`. `device_run()` programs the hardware and starts the job; `dma2d_isr()` completes buffers and finishes the m2m job.
- Dependencies: V4L2 mem2mem/vb2, DMA-contig, clocks/IRQ/platform resources, plus the low-level helpers in `dma2d-hw.c`.
- Integration role: exposes a mem2mem video node, negotiates single-plane RGB-family formats, uses simple controls to switch between fill mode (`V4L2_CID_COLORFX_SET_RGB`) and copy/convert mode, and drives the hardware one buffer pair at a time.
- Risks: control validation is minimal; `dma2d_setup_ctrls()` never checks `handler->error`. `get_frame()` maps output type to `cap` and capture type to `out`, which is easy to misread during maintenance. ISR treats `s == 0` like completion, which may hide hardware anomalies. No explicit abort/job_ready ops beyond basic m2m scheduling.
- Study notes: the fast path is `open -> set formats/controls -> queue buffers -> device_run -> dma2d_config_* -> IRQ completion`. Format negotiation is intentionally permissive and clamps unsupported fourccs back to `formats[0]`.

## `sources/bpf-next/drivers/media/platform/st/stm32/dma2d/dma2d.h`
- Purpose: shared types and public prototypes for the DMA2D driver.
- Important symbols: `enum dma2d_op_mode`, `enum dma2d_cmode`, `enum dma2d_alpha_mode`; `struct dma2d_fmt`; `struct dma2d_frame`; `struct dma2d_ctx`; `struct dma2d_dev`.
- Dependencies: V4L2 device/control headers, platform device support, and the register programming functions implemented in `dma2d-hw.c`.
- Integration role: defines the data model used by both the V4L2 control path and the MMIO programming path.
- Risks: `dma2d_frame` mixes original dimensions, crop metadata, format, alpha/color, and sequencing, but not all fields are used in the visible code yet. `atomic_t num_inst` exists but is unused in this subset.
- Study notes: `cap`, `out`, and `bg` frame slots in `dma2d_ctx` explain how the driver intends to support blending later even though blend handling is still TODO.

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-csi.c`
- Purpose: V4L2 subdev driver for STM32 CSI-2 receiver/bridge hardware, including D-PHY setup, lane mapping, virtual channel control, and async connection to an upstream sensor.
- Important symbols: large register/bitfield block; `stm32_csi_formats[]` maps media-bus codes to CSI datatype/input-format/bpp; `snps_stm32mp25[]` is the PHY tuning table keyed by Mbps. Runtime entry points are `stm32_csi_start`, `stm32_csi_start_vc`, `stm32_csi_enable_streams`, and IRQ accounting.
- Dependencies: clocks, regulators, reset, runtime PM, media controller async notifier, MIPI CSI-2/V4L2 subdev APIs, and remote sensor link-frequency reporting.
- Integration role: sits between a remote CSI-2 source and downstream media entities. It configures PHY/lane merger state from DT and link frequency, exposes sink/source pads, and creates an immutable pad link to the remote subdev when bound.
- Risks: PHY programming is highly hardware-specific and encoded as raw writes/sequences; failures here are hard to debug. Stream enable assumes VC0 only. `stm32_csi_set_pad_format()` mirrors sink to source aggressively, so there is no transform flexibility. Error reporting is counter-based only; no recovery logic beyond stop/start.
- Study notes: study `stm32_csi_parse_dt()` for topology assumptions, then `stm32_csi_start()` for power/PHY bring-up, then `stm32_csi_start_vc()` for packet filtering semantics. JPEG is special-cased as “all data types”.

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmi.c`
- Purpose: V4L2 capture driver for STM32 DCMI, bridging an upstream subdev/sensor to a capture video node with optional crop and optional DMA-to-MDMA chaining through SRAM.
- Important symbols: `struct stm32_dcmi` owns media graph state, vb2 queue, DMA channels, crop/format state, and runtime counters. `dcmi_try_fmt`/`dcmi_set_fmt` negotiate sensor and buffer formats. `dcmi_start_streaming`, `dcmi_start_capture`, `dcmi_process_frame`, and the threaded IRQ path implement capture.
- Dependencies: V4L2 video capture/vb2/media controller async graphing, DMAengine, optional SRAM gen_pool for MDMA chaining, reset/clock/runtime PM, and upstream subdev pad ops.
- Integration role: exports a capture node linked to a discovered source pipeline, propagates formats downstream-to-upstream across media entities, configures bus polarity/BT656 sync, and converts DMA completion/interrupt state into queued capture buffers.
- Risks: the DMA/MDMA preparation path is complex and error-prone, especially SG sizing, reuse descriptors, residue interpretation, and pause/terminate sequencing. Crop logic mutates global `dcmi->crop` during try_fmt. BT656/JPEG/crop interactions are special-cased. Several paths assume upstream subdevs implement modern pad/state ops.
- Study notes: read in this order: async graph init, format tables/init, `dcmi_try_fmt`, then streaming/DMA functions. The distinction between sensor resolution (`sd_framesize`) and final buffer resolution (possibly cropped) is central.

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/Makefile`
- Purpose: object list for the DCMIPP pipeline driver.
- Important symbols/configuration: `stm32-dcmipp-y` groups `dcmipp-core`, `dcmipp-common`, `dcmipp-input`, `dcmipp-byteproc`, and `dcmipp-bytecap`; final object is `stm32-dcmipp.o`.
- Dependencies: controlled by `CONFIG_VIDEO_STM32_DCMIPP`.
- Integration role: makes clear that DCMIPP is built as a composed pipeline of internal entities rather than one monolithic file.
- Risks: low; mostly useful for code navigation.
- Study notes: the object order mirrors the pipeline layers: core/orchestration, common helpers, input bridge, processing block, capture block.

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-bytecap.c`
- Purpose: capture-end video node for the DCMIPP topology. It consumes media-bus frames from upstream DCMIPP entities and exposes a vb2/V4L2 capture interface.
- Important symbols: `dcmipp_bytecap_pix_map_list[]` maps mbus codes to userspace pixel formats. `struct dcmipp_bytecap_device` tracks queue state, active/next buffers, counters, source subdev caching, and MMIO base. `dcmipp_bytecap_start_streaming`, `dcmipp_bytecap_set_next_frame_or_stop`, and IRQ handlers implement double-buffered capture scheduling.
- Dependencies: DCMIPP common helpers/macros, media controller, vb2 DMA-contig, runtime PM, and upstream subdev stream enable/disable.
- Integration role: terminal node in the DCMIPP graph. It validates link format compatibility, manages capture buffer addresses/limits in hardware, and translates frame/vsync/overrun interrupts into buffer lifecycle events.
- Risks: active/next buffer sequencing is subtle and depends on DCMIPP shadow-register behavior at VSYNC. Overrun/frame ordering can leave buffers recycled in unusual ways. `min_queued_buffers = 1` is technically enough for vb2, but the logic often expects a second buffer for smooth restart. JPEG size handling is just `width * height`.
- Study notes: the key design is the hardware-driven active/next swap on VSYNC; read `dcmipp_bytecap_irq_thread()` together with `dcmipp_bytecap_set_next_frame_or_stop()`.

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-byteproc.c`
- Purpose: intermediate DCMIPP V4L2 subdev implementing decimation and crop on byte-stream formats between input and capture entities.
- Important symbols: `dcmipp_byteproc_pix_map_list[]` provides bytes-per-pixel for mbus formats. State is held in pad formats plus sink `compose` and source `crop` rectangles. `dcmipp_byteproc_configure_scale_crop()` converts those rectangles into DCMIPP decimation/crop registers.
- Dependencies: V4L2 subdev pad/state APIs, media controller, DCMIPP common helpers/macros.
- Integration role: pipeline transformer between `dcmipp_input` and `dcmipp_bytecap`. It does not change the mbus code, only geometry. `enable_streams` programs hardware then enables the upstream subdev.
- Risks: transform capabilities are intentionally constrained: JPEG/Bayer disable compose, only 1 or 2 BPP formats can decimate, and decimation factors are quantized (`1/2`, `1/4`). Sink/source crop/compose semantics are non-obvious because hardware order is decimation before crop.
- Study notes: pay attention to the swapped pad semantics documented in comments: compose lives on the sink pad, crop on the source pad. That explains the selection handlers and state updates.

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-common.c`
- Purpose: shared helper implementation for DCMIPP entity/pad allocation and subdev registration.
- Important symbols: `dcmipp_pads_init()` allocates and initializes media pads; `dcmipp_ent_sd_register()` sets up a `v4l2_subdev`, media entity, pads, internal ops, and optional IRQ callbacks; `dcmipp_ent_sd_unregister()` tears subdevs down.
- Dependencies: media entity framework, V4L2 subdev registration, DCMIPP common header types.
- Integration role: removes repeated boilerplate across DCMIPP input/byteproc subdevs.
- Risks: cleanup sequencing matters because pad memory ownership is split between helpers and subdev release paths. `dcmipp_ent_sd_unregister()` cleans media entity before unregistering the subdev, so callers must not touch pad/entity state afterward.
- Study notes: this file is small but central; it explains why DCMIPP internal nodes all embed `struct dcmipp_ent_device`.

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-common.h`
- Purpose: shared constants, helper APIs, MMIO debug wrappers, and the core `dcmipp_ent_device` abstraction for all DCMIPP entities.
- Important symbols: frame limits/default colorimetry macros, `dcmipp_colorimetry_clamp`, `struct dcmipp_ent_device`, registration helpers, and `reg_read/write/set/clear` wrappers that log MMIO access through `dev_dbg`.
- Dependencies: media device, V4L2 device/fwnode, interrupt types, slab allocation.
- Integration role: binds the DCMIPP pipeline together. The main core uses `handler`/`thread_fn` to fan out the shared IRQ across internal entities.
- Risks: macro-based register wrappers evaluate device members directly; callers must pass structures with `.dev` and `.regs`. The comment says `handler_ret` exists in `struct dcmipp_ent_device`, but that field is not actually present in the visible struct, while `dcmipp-core.c` uses it; that visible mismatch is a notable consistency risk in this subset.
- Study notes: the shared IRQ dispatch model and the colorimetry clamp macro are the two most important concepts here.

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-core.c`
- Purpose: top-level DCMIPP platform driver and topology orchestrator. It instantiates internal entities, wires media links, manages async binding to an upstream sensor/bridge, and fans out the shared IRQ.
- Important symbols: `struct dcmipp_pipeline_config` describes per-SoC topologies; `stm32mp13_pipe_cfg` and `stm32mp25_pipe_cfg` define entity sets and links. `dcmipp_create_subdevs`, `dcmipp_create_links`, `dcmipp_graph_init`, and notifier callbacks drive media graph construction.
- Dependencies: V4L2/media device core, async notifier, clocks/reset/runtime PM, DCMIPP common helpers, and per-entity init/release entry points.
- Integration role: root of the DCMIPP subsystem. It chooses MP13 vs MP25 configuration from OF match data, creates the internal input/byteproc/capture chain, links an external subdev into the input entity, and registers subdev nodes/media device.
- Risks: the shared-IRQ fanout depends on every entity setting `handler`/`thread_fn` consistently. Bus-type probing in `dcmipp_graph_notify_bound()` tries multiple endpoint bus types until parse succeeds; correctness depends on V4L2 fwnode parsing behavior. The visible mismatch around `handler_ret` vs `struct dcmipp_ent_device` is especially relevant here because this file reads/writes that field.
- Study notes: read this file first when learning DCMIPP. It gives the architecture and shows that the “driver” is really a composed media pipeline, not one single capture block.

## `sources/bpf-next/drivers/media/platform/st/stm32/stm32-dcmipp/dcmipp-input.c`
- Purpose: DCMIPP input bridge subdev that adapts either parallel/BT656 or CSI-2-fed input into the internal DCMIPP pipeline, including mbus code normalization and hardware input-port programming.
- Important symbols: `dcmipp_inp_pix_map_list[]` maps sink/source mbus codes to parallel `PRCR` format bits, swap-cycle rules, and CSI datatype IDs. `dcmipp_inp_configure_parallel()` and `dcmipp_inp_configure_csi()` program the relevant hardware path. Format negotiation is handled by `dcmipp_inp_set_fmt()`.
- Dependencies: V4L2 subdev/media APIs, MIPI CSI-2 datatype definitions, DCMIPP common helpers, and bus characteristics stored in `ved.bus` / `ved.bus_type`.
- Integration role: first internal DCMIPP entity after the external sensor/bridge. It validates/propagates pad formats, encodes bus-polarity and sync configuration, and selects the hardware input source before upstream streaming starts.
- Risks: sink/source code pairing is table-driven and somewhat permissive (`dcmipp_inp_pix_map_by_code` matches several combinations), so maintenance errors in the table could silently select the wrong conversion path. JPEG is blocked on BT656. CSI “all data types” mode is used for unknown/JPEG cases.
- Study notes: distinguish `code_sink` from `code_src`: some mappings preserve bytes, others normalize ordering (for example YUYV/UYVY cases). This file is where external bus semantics become DCMIPP register settings.
