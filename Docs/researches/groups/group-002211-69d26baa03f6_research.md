## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-isp-video.c`
- Purpose: V4L2/vb2 capture-node implementation for the FIMC-IS ISP DMA output path; it exposes `/dev/fimc-is-isp.capture`, negotiates pixel format, manages vb2 buffers, starts/stops ISP DMA streaming, and completes buffers from the ISP frame-done IRQ.
- Important symbols: `isp_video_capture_*` vb2 callbacks, `fimc_isp_video_irq_handler()`, `isp_video_streamon()/streamoff()`, `isp_video_reqbufs()`, `fimc_isp_video_device_register()/unregister()`, helper `__get_isp_dma2()` for `isp.dma2_output` parameter block.
- Dependencies/config: tightly coupled to `fimc_is` firmware parameter memory (`is_p_region->shared[]`, `is_dma_p_region`, `fimc_is_itf_s_param()`), Exynos media-pipeline helpers in `media-dev.c`, vb2 DMA-contig, and ISP format metadata from `fimc_isp_find_format()`.
- Integration role: bridges media-graph streaming to firmware-backed DMA capture; `streamon` starts the pipeline, queueing all requested buffers populates the firmware DMA address table, and IRQ completion updates vb2 plus hardware buffer mask bookkeeping.
- Risks: `reqbufs_count` allows up to `FIMC_ISP_REQ_BUFS_MAX` (32) while `video->buffers[]` is sized by `FIMC_ISP_MAX_BUFS` (4) in the header, so initial buffer registration can overrun local storage; buffer identity is deduplicated only by plane-0 DMA address; stop-path comments admit DMA-stop synchronization is incomplete.
- Study notes: follow the state bits `ST_ISP_VID_CAP_BUF_PREP`/`ST_ISP_VID_CAP_STREAMING`; the first phase only records all buffers and writes DMA addresses into shared firmware memory, the second phase only toggles buffer-mask bits for already-known buffers.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-isp-video.h`
- Purpose: public interface for the ISP capture video-node module, with build-time stubs when `CONFIG_VIDEO_EXYNOS4_ISP_DMA_CAPTURE` is disabled.
- Important symbols: `fimc_isp_video_device_register()`, `fimc_isp_video_device_unregister()`, `fimc_isp_video_irq_handler()`.
- Dependencies/config: includes `fimc-isp.h`; behavior is entirely gated by `CONFIG_VIDEO_EXYNOS4_ISP_DMA_CAPTURE`.
- Integration role: lets the ISP subdevice code register/unregister the DMA capture node without carrying ifdefs at each call site.
- Risks: stubbed `register()` returns success even when the video node is absent, so callers must tolerate “feature compiled out” behavior.
- Study notes: this header is the seam between always-built ISP subdevice logic and optional DMA-capture support.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-isp.c`
- Purpose: core FIMC-IS ISP subdevice implementation: format tables, pad ops, stream/power control, IRQ dispatch, and V4L2 control handling for ISP image-processing features.
- Important symbols: `fimc_isp_formats[]`, `fimc_isp_find_format()`, `fimc_isp_irq_handler()`, `fimc_isp_subdev_*` ops, `fimc_is_s_ctrl()`, `fimc_isp_subdev_create()/destroy()`.
- Dependencies/config: depends on firmware/hardware helpers from `fimc-is*.h` (`fimc_is_itf_*`, `__is_set_*`, `fimc_is_wait_event()`), on the optional capture node via `fimc-isp-video.h`, and on media-controller pad negotiation.
- Integration role: represents the ISP block as a subdevice with sink/source pads; it powers firmware, propagates active formats from sink to DMA/FIFO sources, and registers the ISP capture video node during `registered()`.
- Risks: several control paths are firmware protocol sensitive; `__ctrl_set_aewb_lock()` programs `ISP_AA_TARGET_AE` in both AE and AWB phases, which is suspicious from the visible code; stream/power sequencing relies on event bits and timeouts, so missed firmware events can stall userspace.
- Study notes: sink format includes CAC margins while source formats subtract them; the DMA source pad mirrors raw Bayer, while the FIFO source pad is forced to JPEG colorspace with `MEDIA_BUS_FMT_YUV10_1X30`.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-isp.h`
- Purpose: ISP-side data structures, constants, debug macro, and exported prototypes shared by ISP core and ISP video-node code.
- Important symbols: size/alignment limits (`FIMC_ISP_*`), pad indices, `struct fimc_isp_ctrls`, `struct isp_video_buf`, `struct fimc_is_video`, `struct fimc_isp`, `ctrl_to_fimc_isp()`.
- Dependencies/config: uses V4L2/media/vb2 types plus `exynos-fimc.h` format structures.
- Integration role: defines the in-memory contract between ISP subdevice control logic and DMA capture logic.
- Risks: `FIMC_ISP_MAX_BUFS` is 4 while request-buffer limits elsewhere allow up to 32; that mismatch matters because the `.c` file indexes `buffers[]` by request count.
- Study notes: two independent locks exist: `video_lock` for node ops and `subdev_lock` for pad/control ops; driver state bits here are only for DMA capture, not full ISP firmware state.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-lite-reg.c`
- Purpose: low-level MMIO programming helpers for the FIMC-LITE camera host interface.
- Important symbols: reset/IRQ helpers (`flite_hw_reset()`, `flite_hw_clear_pending_irq()`), source/output programming (`flite_hw_set_source_format()`, `flite_hw_set_camera_bus()`, `flite_hw_set_output_dma()`), buffer-ring helpers (`flite_hw_set_dma_buffer()`, `flite_hw_mask_dma_buffer()`), debug dump.
- Dependencies/config: uses `fimc-lite-reg.h` bitfields, `struct fimc_lite`, source metadata from `exynos-fimc.h`, and V4L2 logging.
- Integration role: isolates register writes from policy logic in `fimc-lite.c`; all start/stop/config-update/IRQ buffer programming flows call into this file.
- Risks: unsupported input pixel code silently falls back to entry 0 after warning; DMA register selection depends on SoC `max_dma_bufs`, so incorrect drvdata can corrupt buffer sequencing.
- Study notes: the hardware differentiates DMA vs ISP output in interrupt masks and DMA enable; crop is programmed as input-window offsets and compose as DMA-window offsets.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-lite-reg.h`
- Purpose: register offsets, bit definitions, and helper prototypes for FIMC-LITE hardware access.
- Important symbols: `FLITE_REG_*` macros for source format, global control, DMA format/window, status/IRQ bits, and inline `flite_hw_set_dma_buf_mask()`.
- Dependencies/config: shared by `fimc-lite.c` and `fimc-lite-reg.c`; requires `struct fimc_lite`.
- Integration role: ABI-like hardware contract for MMIO programming; this is the authoritative map for FIMC-LITE register layout in this subset.
- Risks: many fields are raw bit encodings with minimal type safety; call sites must preserve unrelated bits carefully.
- Study notes: note the distinction between IRQ mask bits in `CIGCTRL` where `1` disables an interrupt, and status bits in `CISTATUS`; output buffer address registers scale from single-buffer `CIOSA` to `CIOSAN(n)`.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-lite.c`
- Purpose: full FIMC-LITE driver: platform probe/remove, V4L2 subdevice + capture video-node creation, vb2 queue management, IRQ-driven DMA capture, crop/compose negotiation, and PM suspend/resume.
- Important symbols: `fimc_lite_formats[]`, `fimc_lite_find_format()`, streaming/vb2 callbacks, `flite_irq_handler()`, subdev pad ops, `fimc_lite_probe()`, PM callbacks, SoC-specific `fimc_lite_drvdata_*`.
- Dependencies/config: depends on `fimc-lite-reg.*` for MMIO, `media-dev.c` for pipeline open/close/stream calls, vb2 DMA-contig, OF matching, runtime PM, and graph-linked sensor discovery.
- Integration role: serves both as a standalone DMA capture endpoint and as a feeder into FIMC-IS via its ISP source pad; `out_path` switches behavior between video-node DMA and internal ISP forwarding.
- Risks: queueing and completion are split across `active_buf_q`/`pending_buf_q` under spinlock and IRQ context, so state-bit consistency is critical; `fimc_lite_streamon()` returns `0` even on some vb2 streamon failures after `goto err_p_stop`, which can hide errors; suspend/resume requeues buffers by calling `buffer_queue()` directly, so state assumptions matter.
- Study notes: cropping is sink-pad based and composing is video-node based because hardware cannot scale; raw Bayer output format is forced to match sensor input, while YUV permits some output format flexibility.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-lite.h`
- Purpose: FIMC-LITE shared types, state bits, queue helpers, and public constants.
- Important symbols: `struct flite_drvdata`, `struct flite_frame`, `struct flite_buffer`, `struct fimc_lite`, state enum (`ST_FLITE_*`), queue helper inlines, `fimc_lite_active()`.
- Dependencies/config: shared across `fimc-lite.c` and register code; relies on V4L2/media/vb2 and `exynos-fimc.h`.
- Integration role: defines driver-private state layout used by platform, subdevice, and video-node paths.
- Risks: `fimc_lite_active()` acquires `slock`, so callers must avoid nesting with the same lock held; queue-pop helpers assume non-empty lists.
- Study notes: `out_path` is atomic because media-link setup changes routing outside normal stream state; `reqbufs_count` and `buf_index` drive DMA start-address slot rotation.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-m2m.c`
- Purpose: memory-to-memory V4L2 device for the classic FIMC postprocessor, including m2m scheduling, vb2 queues, format/crop negotiation, and hardware kick-off.
- Important symbols: `fimc_m2m_job_finish()`, `fimc_device_run()`, `fimc_try_fmt_mplane()`, `fimc_m2m_s_fmt_mplane()`, selection handlers, `queue_init()`, `fimc_register_m2m_device()/unregister()`.
- Dependencies/config: built on `v4l2_m2m`, vb2 DMA-contig, generic FIMC core/frame/scaler helpers from `fimc-core.h`/`fimc-reg.h`, and runtime PM.
- Integration role: turns the FIMC block into a stateless queued transformer: source/destination buffers are prepared, hardware is reprogrammed when context params changed, then job completion feeds back into the v4l2-m2m scheduler.
- Risks: stream stop forcibly errors queued buffers after a shutdown wait; correct operation depends on `ctx->state & FIMC_PARAMS` being maintained whenever crop/compose/format/rotation changes occur.
- Study notes: format bounds depend on SoC variant limits and tiled-vs-linear layout; crop is on OUTPUT buffers and compose is on CAPTURE buffers, with inverted-crop quirk advertised on the video device.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-reg.c`
- Purpose: low-level register programming helpers for the classic FIMC block used by capture and m2m paths.
- Important symbols: reset, rotation/flip helpers, scaler setup (`fimc_hw_set_prescaler()/set_mainscaler()`), DMA path setup (`fimc_hw_set_in_dma()/set_out_dma()`), camera input configuration, capture activation/deactivation, writeback SYSREG programming.
- Dependencies/config: uses `fimc-reg.h` register definitions, `fimc-core.h` context/frame/scaler structures, and optional `regmap` access to system registers for ISP writeback.
- Integration role: central hardware abstraction for FIMC datapath programming; higher-level code computes formats/scaling/crops and this file turns them into register writes.
- Risks: many helpers assume caller-prepared frame fields and DMA offsets are already valid; writeback configuration uses external SYSREG state and SoC-specific assumptions (`fimc->id < 3`).
- Study notes: rotation chooses input or output rotator based on sink/output path; tiled format handling lives in DMA parameter programming, not in generic format negotiation.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-reg.h`
- Purpose: register map and helper declarations for the classic FIMC block.
- Important symbols: `FIMC_REG_*` offsets/bitfields for camera source, crop offsets, target format, scaler, DMA, MIPI image format, frame buffer sequencing, and SYSREG writeback bits; inline `fimc_hw_set_dma_seq()`.
- Dependencies/config: included by higher-level FIMC code and `fimc-reg.c`.
- Integration role: defines the hardware-facing ABI for classic FIMC programming and capture/m2m interrupt bookkeeping.
- Risks: substantial use of encoded magic bit patterns; incorrect register composition can cross-couple features like CSC mode, JPEG path, or interlace.
- Study notes: several macros embed range-style enums (`RGB444...RGB888`, etc.) in call sites; watch which fields refer to original frame size versus cropped/real size.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/media-dev.c`
- Purpose: top-level media-device orchestrator for Exynos camera pipelines; it discovers platform entities and sensors, creates media links, powers/streams pipelines, exposes sensor clocks, and mediates dynamic link changes.
- Important symbols: pipeline helpers (`fimc_pipeline_prepare()`, `fimc_pipeline_s_power()`, `__fimc_pipeline_s_stream()`), entity registration helpers, DT sensor parsing, link creation helpers, `fimc_md_link_notify()`, clock-provider support, async notifier callbacks, `fimc_md_probe()/remove()`.
- Dependencies/config: depends on all subdrivers in this subset (`fimc`, `fimc-lite`, `fimc-is`, `mipi-csis`), media-controller graph APIs, async subdev framework, OF graph parsing, and Linux clock framework.
- Integration role: this is the glue layer that turns independent capture/ISP/CSIS blocks plus sensors into a coherent media graph with power-ordering and stream-ordering rules.
- Risks: pipeline open/close intentionally never hard-fails when no sensor subdev is present, which helps configuration but can defer failures to stream time; link-notify walks active graphs and reopens/closes video pipelines around link changes, so graph-state correctness is critical.
- Study notes: default links are created by sensor order and entity order; FIMC-IS pipelines additionally enable `pxl_async1` writeback clock; user can switch between host-managed `vid-dev` and userspace-managed `sub-dev` configuration through the `subdev_conf_mode` sysfs attribute.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/media-dev.h`
- Purpose: shared media-device topology/types for the Exynos camera stack.
- Important symbols: node-name constants, `enum fimc_subdev_index`, `struct fimc_pipeline`, `struct fimc_sensor_info`, `struct fimc_md`, helpers `entity_to_fimc_mdev()`, `notifier_to_fimc_md()`, graph lock wrappers, `fimc_md_is_isp_available()`.
- Dependencies/config: ties together FIMC core, FIMC-LITE, CSIS, V4L2/media, and clock-provider structures.
- Integration role: provides the shared in-memory model for global media graph registration and pipeline traversal.
- Risks: `struct fimc_md` owns cross-driver pointers and graph iterators, so lifetime ordering between platform child devices and media-device teardown matters.
- Study notes: `sensor[].pdata` is the per-source transport description propagated into host drivers; `host` notification linkage is only described here and set up from `media-dev.c`.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/mipi-csis.c`
- Purpose: Samsung MIPI-CSI2 receiver subdevice driver covering DT parsing, PM, PHY/regulator/clock management, format negotiation, stream control, IRQ handling, and non-image packet capture.
- Important symbols: `struct csis_state`, `s5pcsis_formats[]`, `s5pcsis_start_stream()/stop_stream()`, pad ops, `s5pcsis_irq_handler()`, DT parser, PM suspend/resume, OF match table with per-SoC interrupt masks.
- Dependencies/config: uses generic PHY, regulators, clocks, runtime PM, media subdev APIs, and OF endpoint parsing; integrates upward through `media-dev.c`.
- Integration role: converts external MIPI sensor traffic into an internal media-graph source entity, preserving media-bus format and resolution across sink/source pads.
- Risks: stream enable resumes PM before taking the state mutex, so stream/power races rely on `state->flags`; non-image packet buffer is a one-shot pointer cleared in IRQ context, so consumers must rearm it each use.
- Study notes: active format is shared between sink and source pads; data alignment switches between 32-bit and 24-bit based on selected pixel code; suspend resumes streaming automatically if `ST_STREAMING` was still set.

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/mipi-csis.h`
- Purpose: minimal public constants for the MIPI-CSIS driver.
- Important symbols: driver/subdev names, entity count, lane limits, pad indices/count, default frame size.
- Dependencies/config: shared by `mipi-csis.c` and media-device glue.
- Integration role: provides stable identifiers and topology constants used when registering and linking CSIS entities.
- Risks: fixed `CSIS_MAX_ENTITIES` and per-instance lane caps are compile-time assumptions for supported SoCs.
- Study notes: only two pads exist, so CSIS is modeled as a pure sink-to-source bridge without local crop/compose state.

## `sources/bpf-next/drivers/media/platform/samsung/s3c-camif/Kconfig`
- Purpose: Kconfig entry for the older Samsung S3C64XX CAMIF driver, not the Exynos4 FIMC/FIMC-IS stack above.
- Important symbols/config: `CONFIG_VIDEO_S3C_CAMIF`, dependencies on `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `I2C`, `PM`, and `ARCH_S3C64XX || COMPILE_TEST`; selects `MEDIA_CONTROLLER`, `VIDEO_V4L2_SUBDEV_API`, `VIDEOBUF2_DMA_CONTIG`.
- Dependencies/config: module builds as `s3c-camif`.
- Integration role: build-system switch enabling a separate platform driver family.
- Risks: selecting media-controller/vb2 infrastructure means enabling this option pulls in nontrivial media stack dependencies.
- Study notes: this file is only build metadata; no runtime behavior is visible here.

## `sources/bpf-next/drivers/media/platform/samsung/s3c-camif/Makefile`
- Purpose: object list and final module target for the S3C CAMIF driver.
- Important symbols/config: `s3c-camif-objs := camif-core.o camif-capture.o camif-regs.o`, `obj-$(CONFIG_VIDEO_S3C_CAMIF) += s3c-camif.o`.
- Dependencies/config: tied directly to the Kconfig symbol above.
- Integration role: composes the driver from three translation units into one kernel object/module.
- Risks: none in logic terms; it is straightforward build wiring.
- Study notes: useful for locating the implementation split if further research expands beyond the current subset.
