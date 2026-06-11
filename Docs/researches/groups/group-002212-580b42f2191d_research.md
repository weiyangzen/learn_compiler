## `sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-capture.c`
- Purpose: V4L2/video-node side of the S3C CAMIF driver. It owns vb2 queueing, file operations, ioctls, controls, IRQ-driven buffer rotation, sensor power/stream state, and the CAMIF subdev pad ops for format/crop negotiation.
- Important symbols: `start_streaming`/`stop_streaming`, `s3c_camif_irq_handler`, `s3c_camif_vidioc_*`, `s3c_camif_streamon/off`, `camif_reinitialize`, `sensor_set_power`, `sensor_set_streaming`, `ST_VP_*` state bits, `camif_pipeline_validate`.
- Dependencies/integration: calls low-level register helpers from `camif-regs.c`, scaler/format helpers from `camif-core.c`, vb2 DMA-contig, media controller pipeline APIs, and a remote sensor subdev via `v4l2_subdev_call`. Video nodes and the CAMIF subdev are both configured here.
- Risks/study notes: state transitions are split across mutex and spinlock domains and rely on IRQ completion for orderly stop; timeout falls back to forced shutdown. DMA address derivation assumes one contiguous memory plane even for planar YUV. `__camif_try_compose()` is effectively unimplemented for s3c64xx. Pipeline validation only checks the sensor source format against cached CAMIF sink format, not the entire graph.

## `sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-core.c`
- Purpose: device-level bring-up/teardown for CAMIF: format lookup, scaler factor calculation, clocks, sensor registration, media graph construction, IRQ registration, probe/remove, runtime PM, and SoC variant tables.
- Important symbols: `camif_formats[]`, `s3c_camif_find_format`, `s3c_camif_get_scaler_config`, `camif_register_sensor`, `camif_create_media_links`, `s3c_camif_probe/remove`, `s3c244x_camif_variant`, `s3c6410_camif_variant`.
- Dependencies/integration: binds platform data (`gpio_get/gpio_put`, sensor I2C info), instantiates the sensor subdev, registers the internal CAMIF subdev and both video nodes, and wires them into a media-device topology.
- Risks/study notes: `camif_register_sensor()` tolerates `get_fmt` failure and leaves initial synchronization best-effort until later pipeline validation. Clock acquisition/preparation is manual rather than devm-managed. Variant tables drive most behavior limits; understanding `vp_pix_limits`, `pix_limits`, and `ip_revision` is key before changing scaling/crop logic.

## `sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-core.h`
- Purpose: shared ABI for the CAMIF driver internals: constants, state bits, format/scaler/frame/device structs, queue helpers, and cross-file prototypes.
- Important symbols: `struct camif_dev`, `struct camif_vp`, `struct camif_fmt`, `struct camif_scaler`, `struct camif_buffer`, `ST_VP_*`, `FMT_FL_*`, `VP_CODEC/VP_PREVIEW`, `CAMIF_SD_PAD_*`.
- Dependencies/integration: included by both control-path and register-path files; also pulls in media/V4L2 and Samsung platform interface headers.
- Risks/study notes: inline queue helpers directly mutate `active_buffers` and assume caller-side locking/emptiness checks. `rotation` exists in `camif_vp`, but visible code uses it only for scaler math and target size swapping, so rotation support looks partial from this subset.

## `sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-regs.c`
- Purpose: register programming layer for CAMIF hardware reset, bus format, crop, DMA addresses, scaler, capture enable/disable, effects, test patterns, and debug dumps.
- Important symbols: `camif_hw_reset`, `camif_hw_set_source_format`, `camif_hw_set_camera_crop`, `camif_hw_set_output_dma`, `camif_hw_set_target_format`, `camif_hw_set_scaler`, `camif_hw_enable_capture`, `camif_hw_disable_capture`.
- Dependencies/integration: consumes `camif_dev/camif_vp` state from `camif-core.h` and register definitions/macros from `camif-regs.h`; all higher-level streaming code funnels through these helpers.
- Risks/study notes: `camif_get_dma_burst()` can leave burst values at zero after a warning if width/stride assumptions are violated. `camif_hw_enable_capture()` and `_disable_capture()` mutate the shared `camif->stream_count`, so caller locking discipline matters. Rotation registers are not visibly programmed here even though size/scaler code is rotation-aware.

## `sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-regs.h`
- Purpose: CAMIF register map and bitfield definitions, plus prototypes for the low-level hardware helpers.
- Important symbols: `S3C_CAMIF_REG_*`, `CISRCFMT_*`, `CIGCTRL_*`, `CITRGFMT_*`, `CICTRL_*`, `CISCCTRL_*`, `CIIMGCPT_*`, `CIIMGEFF_*`, and `camif_hw_get_status()`.
- Dependencies/integration: central contract between high-level capture logic and MMIO programming code.
- Risks/study notes: many macros are SoC-revision-specific and reused across codec/preview paths through computed offsets; small offset mistakes would misprogram another path. `CITRGFMT_ROT90_PR` exists, but no visible user in this subset.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/Kconfig`
- Purpose: build-time switch for the Samsung S5P/Exynos4 G2D mem2mem driver.
- Important symbols/configuration: `CONFIG_VIDEO_SAMSUNG_S5P_G2D`, dependencies on `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, and SoC arch symbols, plus selects for `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`.
- Dependencies/integration: enables the `s5p-g2d` module/object set from the adjacent Makefile.
- Risks/study notes: availability is intentionally limited to mem2mem/V4L2 environments and matching Samsung platforms or `COMPILE_TEST`.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/Makefile`
- Purpose: object composition for the G2D driver.
- Important symbols/configuration: `s5p-g2d-objs := g2d.o g2d-hw.o`, `obj-$(CONFIG_VIDEO_SAMSUNG_S5P_G2D) += s5p-g2d.o`.
- Dependencies/integration: stitches the ioctl/m2m logic and the MMIO helper layer into one loadable driver.
- Risks/study notes: no optional per-SoC split objects here; runtime variant selection happens in code.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/g2d-hw.c`
- Purpose: minimal MMIO helper layer for the G2D engine: reset, source/destination geometry, addresses, ROP, flip, stretch, command, start, and IRQ clear.
- Important symbols: `g2d_reset`, `g2d_set_src_size`, `g2d_set_dst_size`, `g2d_set_v41_stretch`, `g2d_start`, `g2d_clear_int`.
- Dependencies/integration: called from `device_run()` in `g2d.c`; register offsets come from `g2d-regs.h`, frame metadata from `g2d.h`.
- Risks/study notes: scaling ratios divide by destination crop width/height, so zero-sized selections would be hazardous. Source/destination coordinate packing uses only low 12 bits.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/g2d-regs.h`
- Purpose: register map, color-mode encodings, command bits, and basic hardware limits for the G2D block.
- Important symbols: `SOFT_RESET_REG`, `BITBLT_*`, `SRC_*`, `DST_*`, `COLOR_MODE()`, `ROP4_COPY`, `ROP4_INVERT`, `MAX_WIDTH`, `MAX_HEIGHT`, `CMD_V3_ENABLE_STRETCH`.
- Dependencies/integration: used by both the hardware helper layer and higher-level format definitions in `g2d.c`.
- Risks/study notes: this file exposes the engine as a fairly raw BitBLT pipeline; unsupported features like masking/pattern/clipping have register definitions but no visible driver plumbing in this subset.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/g2d.c`
- Purpose: full V4L2 mem2mem driver for the Samsung 2D accelerator, including formats, queues, controls, crop/compose, job submission, ISR, probe/remove, and OF-based variant selection.
- Important symbols: `formats[]`, `g2d_qops`, `queue_init`, `g2d_setup_ctrls`, `device_run`, `g2d_isr`, `g2d_probe/remove`, `g2d_ioctl_ops`, `exynos_g2d_match`.
- Dependencies/integration: sits on vb2 DMA-contig and v4l2-m2m; uses `g2d-hw.c` for MMIO; clocks are prepared at probe and gate-enabled per job.
- Risks/study notes: selection validation only rejects negative offsets, not zero/oversized rectangles, so hardware programming later may see invalid geometry. `vidioc_g_selection()` appears to swap stored offsets (`left = o_height`, `top = o_width`), which is worth auditing. Driver state is single-current-context (`dev->curr`) and completion assumes exactly one queued src/dst buffer per job.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/g2d.h`
- Purpose: shared internal types and prototypes for the G2D driver.
- Important symbols: `struct g2d_dev`, `struct g2d_ctx`, `struct g2d_frame`, `struct g2d_fmt`, `struct g2d_variant`, `TYPE_G2D_3X`, `TYPE_G2D_4X`.
- Dependencies/integration: used by `g2d.c` and `g2d-hw.c`; ties V4L2 m2m state to hardware state.
- Risks/study notes: `num_inst` exists but is not used in the visible code. The frame model stores crop size plus offsets and cached derived fields (`stride`, `bottom`, `right`, `size`), so format/selection changes must keep them consistent.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/Kconfig`
- Purpose: build-time switch for the Samsung JPEG mem2mem codec driver.
- Important symbols/configuration: `CONFIG_VIDEO_SAMSUNG_S5P_JPEG`, dependencies on `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, Samsung arch symbols, and selects for `VIDEOBUF2_DMA_CONTIG` and `V4L2_MEM2MEM_DEV`.
- Dependencies/integration: gates compilation of the multi-variant JPEG driver bundle.
- Risks/study notes: one Kconfig entry covers several IP generations; most divergence is deferred to runtime variant tables in code.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/Makefile`
- Purpose: object composition for the JPEG driver.
- Important symbols/configuration: `s5p-jpeg-objs := jpeg-core.o jpeg-hw-exynos3250.o jpeg-hw-exynos4.o jpeg-hw-s5p.o`.
- Dependencies/integration: core logic is linked with three hardware backends and selected at runtime by the variant table.
- Risks/study notes: all backends are always built when enabled, so cross-backend header drift matters.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-core.c`
- Purpose: main V4L2 mem2mem JPEG codec driver covering encode/decode formats, quantization/Huffman tables, JPEG header parsing, queue/control/ioctl handling, variant-specific run paths, IRQ handlers, probe/remove, and runtime PM.
- Important symbols: `sjpeg_formats[]`, `qtbl_*`/`hdctbl*`/`hactbl*`, `s5p_jpeg_parse_hdr`, `s5p_jpeg_find_format`, `s5p_jpeg_try_fmt_*`, `s5p_jpeg_s_fmt`, `s5p_jpeg_device_run`, `exynos4_jpeg_device_run`, `exynos3250_jpeg_device_run`, the three IRQ handlers, and `s5p_jpeg_variant` instances.
- Dependencies/integration: orchestrates vb2 DMA-contig, v4l2-m2m, per-file controls, and backend-specific register helper APIs from `jpeg-hw-*.c`. Two video nodes are registered: encoder and decoder.
- Risks/study notes: decode path parses user-provided JPEG headers in kernel context and supports baseline-style structures only from what is visible here. Many raw formats are modeled as a single contiguous vb2 plane even when logically planar. Variant quirks are substantial: Exynos4 subsampling downgrades, Exynos3250 crop/downscale limits, Exynos5433 table parsing, and resolution-change events that require userspace STREAMOFF/STREAMON handling.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-core.h`
- Purpose: shared internal definitions for the JPEG driver: device/context/queue structs, format flags, variant descriptors, marker bookkeeping, and common constants.
- Important symbols: `struct s5p_jpeg`, `struct s5p_jpeg_ctx`, `struct s5p_jpeg_fmt`, `struct s5p_jpeg_q_data`, `struct s5p_jpeg_variant`, `SJPEG_FMT_FLAG_*`, `SJPEG_*` version enums, `JPEGCTX_*`.
- Dependencies/integration: included by the core and all hardware backends; ties mem2mem/V4L2 abstractions to per-SoC register helpers.
- Risks/study notes: queue data caches parsed-marker positions (`dht`, `dqt`, `sos`, `sof`), so decode correctness depends on `s5p_jpeg_parse_hdr()` populating them consistently. Variant bitfields (`hw3250_compat`, `htbl_reinit`, `hw_ex4_compat`) are central behavior switches.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos3250.c`
- Purpose: Exynos3250/5420-style JPEG register programming backend for reset, DMA issue counts, format selection, addresses/strides/offsets, quant/Huffman selection, scaling, timer, interrupts, and start/restart.
- Important symbols: `exynos3250_jpeg_reset`, `*_input_raw_fmt`, `*_output_raw_fmt`, `*_imgadr`, `*_stride`, `*_offset`, `*_dec_scaling_ratio`, `*_interrupts_enable`, `*_compressed_size`.
- Dependencies/integration: called from `exynos3250_jpeg_device_run()` and `exynos3250_jpeg_irq()` in `jpeg-core.c`; register definitions come from `jpeg-regs.h`.
- Risks/study notes: format programming is large switch logic keyed by V4L2 fourcc; any missing case becomes silent default-zero register values. Reset/power-on sequences rely on polling with fixed iteration bounds. Scale factor API only accepts power-of-two style ratios 1/2/4/8.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos3250.h`
- Purpose: prototype header for the Exynos3250 JPEG backend.
- Important symbols: declarations for reset, raw-format setup, DMA addresses, stride/offset, timer, scaling, and IRQ status helpers.
- Dependencies/integration: included by `jpeg-core.c` and the backend C file.
- Risks/study notes: visible declaration drift exists: `exynos3250_jpeg_outform_raw()` and `exynos3250_jpeg_set_timer_status()` are declared here, but the shown implementation uses `exynos3250_jpeg_output_raw_fmt()` and has no `set_timer_status()` definition.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos4.c`
- Purpose: Exynos4/5433-style JPEG register backend for reset, mode selection, image/output format, interrupt enable, stream/frame addresses, table selection, and decoded format/status access.
- Important symbols: `exynos4_jpeg_sw_reset`, `exynos4_jpeg_set_enc_dec_mode`, `__exynos4_jpeg_set_img_fmt`, `__exynos4_jpeg_set_enc_out_fmt`, `exynos4_jpeg_set_interrupt`, `exynos4_jpeg_set_frame_buf_address`, `exynos4_jpeg_get_stream_size`.
- Dependencies/integration: used by `exynos4_jpeg_device_run()` and `exynos4_jpeg_irq()` in `jpeg-core.c`; supports both classic Exynos4 and Exynos5433 with version-dependent bit encodings.
- Risks/study notes: image format and encoded-output format programming are multiplexed through shared registers, so call ordering matters. Only the formats visible in the switch are supported here; unsupported fourccs leave whatever default bits survive masking.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-exynos4.h`
- Purpose: prototype header for the Exynos4/5433 JPEG backend.
- Important symbols: declarations for reset, mode, img/stream setup, table selection, and status helpers.
- Dependencies/integration: consumed by `jpeg-core.c`.
- Risks/study notes: header drift is visible here too: `exynos4_jpeg_set_enc_tbl()` is declared but no matching implementation is shown in this subset.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-s5p.c`
- Purpose: original S5P JPEG register backend for reset, power, encode/decode mode, subsampling, restart interval, interrupt enables, raw output mode, addresses, coefficients, start, status, and compressed-size reads.
- Important symbols: `s5p_jpeg_reset`, `s5p_jpeg_input_raw_mode`, `s5p_jpeg_proc_mode`, `s5p_jpeg_subsampling_mode`, `s5p_jpeg_enc_stream_int`, `s5p_jpeg_outform_raw`, `s5p_jpeg_clear_int`.
- Dependencies/integration: used by `s5p_jpeg_device_run()` and `s5p_jpeg_irq()` in `jpeg-core.c`.
- Risks/study notes: reset and completion are polling/status-register based with no timeout in the reset loop. This backend only visibly supports encode input `RGB565` or raw 4:2:2 and decode output 4:2:2/4:2:0.

## `sources/bpf-next/drivers/media/platform/samsung/s5p-jpeg/jpeg-hw-s5p.h`
- Purpose: prototype header and common limits/constants for the original S5P JPEG backend.
- Important symbols: `S5P_JPEG_MIN/MAX_*`, `S5P_JPEG_RAW_IN_*`, `S5P_JPEG_RAW_OUT_*`, and the `s5p_jpeg_*` backend prototypes.
- Dependencies/integration: included by `jpeg-core.c` and `jpeg-hw-s5p.c`.
- Risks/study notes: width/height limits here are also used by shared format-validation code in `jpeg-core.c`, so changing them would affect all S5P-style queue negotiation.
