## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_hw_h264_dec.c`
Purpose: programs the Rockchip VDPU2 H.264 stateless decoder for one frame. It translates V4L2 stateless H.264 controls in `ctx->h264_dec.ctrls` into hardware register writes, then starts decode in `rockchip_vpu2_h264_dec_run()`.

Important symbols/configuration: the file is mostly register field macros for SWREG 50-115 and DPB reference slots. `set_params()` maps SPS/PPS/decode params to mode/endian/field/CABAC/QP/frame-number registers. `set_ref()` writes P/B reference lists, long-term/valid bitmaps, and all DPB DMA addresses. `set_buffers()` binds bitstream, destination frame, optional direct-MV buffer for higher profiles, and the auxiliary qtable buffer.

Dependencies/integration: depends on `hantro_h264_dec_prepare_run()`, `hantro_end_prepare_run()`, `hantro_h264_get_ref_nbr()`, `hantro_h264_get_ref_buf()`, `hantro_get_src_buf()/dst_buf()`, VB2 DMA helpers, and V4L2 H.264 control structs. It is selected as the H.264 decode `run` op by Rockchip VDPU2 variants in `rockchip_vpu_hw.c`.

Risks/study notes: field handling is subtle; bottom-field output and DMV offsets depend on width/MB geometry. Many register values are hard-coded policy choices (`DEC_MAX_BURST(16)`, reference buffer disabled, start bit 0). The `profile_idc > 66` branches gate motion-vector output and DMV layout, so profile/chroma mismatches are likely failure points.

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_hw_jpeg_enc.c`
Purpose: drives the Rockchip VEPU2 JPEG baseline encoder for one shot and reports produced payload size on completion.

Important symbols/configuration: `rockchip_vpu2_set_src_img_ctrl()` configures row length, right/bottom overfill cropping, and input pixel format. `rockchip_vpu2_jpeg_enc_set_buffers()` programs output stream address/limit and 1/2/3-plane input addresses. `rockchip_vpu2_jpeg_enc_set_qtable()` writes luma then chroma quant tables in hardware-specific order; the comment explicitly warns the two contiguous loops must stay separate. `rockchip_vpu2_jpeg_enc_run()` assembles the JPEG header in software via `hantro_jpeg_header_assemble()`, writes encoder mode/endian/burst settings, then starts hardware. `rockchip_vpu2_jpeg_enc_done()` derives bytes used from `VEPU_REG_STR_BUF_LIMIT`.

Dependencies/integration: uses `hantro_jpeg_ctx`, `ctx->vpu_dst_fmt->header_size`, VB2 DMA/VADDR helpers, and register definitions from `rockchip_vpu2_regs.h`. Wired up as JPEG encode ops in `rockchip_vpu_hw.c`.

Risks/study notes: output buffer accounting assumes the header is prewritten and hardware only fills entropy-coded data after it. Plane count >3 is only guarded by `WARN_ON`. `bytesused` comes from a register divided by 8, so the unit contract with hardware matters.

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_hw_mpeg2_dec.c`
Purpose: configures VDPU2 for stateless MPEG-2 slice decoding.

Important symbols/configuration: register macros cover decoder mode 5 and MPEG-2-specific picture/fcode fields. `rockchip_vpu2_mpeg2_dec_set_quantisation()` copies the V4L2 quantization matrices into a DMA buffer and points hardware at it. `rockchip_vpu2_mpeg2_dec_set_buffers()` resolves forward/backward references from timestamps, handles frame vs top/bottom field addressing, and writes current/ref buffer base registers. `rockchip_vpu2_mpeg2_dec_run()` programs generic decode setup, MPEG-2 picture flags, motion vector codes, qtable, buffers, then sets `DEC_E`.

Dependencies/integration: relies on V4L2 stateless MPEG-2 controls, `hantro_get_ref()`, `hantro_mpeg2_dec_copy_qtable()`, and VB2 DMA helpers. Exported through Rockchip VDPU2 codec-op tables.

Risks/study notes: field-picture reference selection logic is dense and easy to regress. When a forward/backward ref is absent it falls back to the current frame buffer, which is a hardware compatibility choice worth preserving. Endianness differs from the H.264 path (`DEC_IN_ENDIAN(1)` here).

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_hw_vp8_dec.c`
Purpose: programs VDPU2 for stateless VP8 decode, including partition layout, loop filter, segmentation, quantization, and reference management.

Important symbols/configuration: the file defines raw register offsets plus `struct hantro_reg` descriptors used by `hantro_reg_write()`. `cfg_lf()`, `cfg_qp()`, `cfg_parts()`, `cfg_tap()`, `cfg_ref()`, and `cfg_buffers()` each map one VP8 syntax area into registers or DMA addresses. `cfg_parts()` is the critical bitstream parser-side logic: it computes aligned control-partition and DCT partition base addresses/start bits from `first_part_size`, `first_part_header_bits`, and `dct_part_sizes`. `rockchip_vpu2_vp8_dec_run()` also performs a codec reset before register programming because prior internal state corrupts multi-instance decoding.

Dependencies/integration: depends on V4L2 VP8 stateless frame controls, `hantro_vp8_prob_update()`, `hantro_vp8_dec_mc_filter`, segment/probability DMA buffers in `ctx->vp8_dec`, and the generic reset hook in `ctx->codec_ops`.

Risks/study notes: the explicit reset is a hardware workaround and functionally important. Partition address math uses `DEC_8190_ALIGN_MASK`; off-by-one/alignment errors here would be catastrophic. Missing refs fall back to the destination buffer and only emit debug logs.

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu2_regs.h`
Purpose: central hardware register/bitfield header for Rockchip VEPU2/VDPU2 blocks. It is effectively the software ABI to these VPU generations.

Important symbols/configuration: encoder definitions cover VP8/JPEG/H.264-related registers such as `VEPU_REG_JPEG_*`, `VEPU_REG_ENCODE_START`, endian control, AXI, interrupt bits, and many VP8 tuning fields. Decoder definitions cover generic control, H.264 list/reference/picture fields, VP8 filter/partition fields, buffer addresses, and interrupt/status bits. `AV1_SWREG` is not here; that lives in the VPU981 header.

Dependencies/integration: included by implementation files such as the JPEG encoder, Rockchip hardware-variant table, and any code using symbolic VEPU2/VDPU2 registers rather than local macros.

Risks/study notes: this header mixes several codec generations/modes in one namespace, so accidental cross-use is possible. A few macros appear typo-prone or duplicated (`BIRST` spellings, reused register addresses), so driver code must pair them carefully with the correct engine.

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu981_hw_av1_dec.c`
Purpose: full AV1 stateless decode driver for Rockchip VPU981, including context allocation, reference tracking, segmentation, loop filter/CDEF/LR/superres/film grain setup, probability-table management, input/output buffer programming, and optional post-processing.

Important symbols/configuration: `rockchip_vpu981_av1_dec_init()/exit()` allocate/free coherent buffers for global motion models, tile metadata, film grain, probability tables, tile sync, and per-tile filter/restoration columns. `rockchip_vpu981_av1_dec_prepare_run()` fetches AV1 V4L2 controls and resizes tile-column buffers. Reference management is handled by `rockchip_vpu981_av1_dec_frame_ref()`, `*_clean_refs()`, `rockchip_vpu981_get_frame_index()`, and order-hint helpers. Programming helpers include `*_set_global_model`, `*_set_tile_info`, `*_set_reference_frames`, `*_set_segmentation`, `*_set_loopfilter`, `*_set_picture_dimensions`, `*_set_cdef`, `*_set_lr`, `*_set_fgs`, `*_set_prob`, and buffer setters. `rockchip_vpu981_av1_dec_run()` sequences all of that, programs decode/timeout/bus knobs, and asserts `av1_dec_e`. Postproc hooks configure output expansion from internal tiled/half-res style buffers to linear NV12/NV15/P010.

Dependencies/integration: tightly coupled to V4L2 AV1 stateless controls, `hantro_av1_dec_hw_ctx`, `hantro_decoded_buffer` AV1 offsets, helper routines like `rockchip_av1_set_default_cdfs()`, `rockchip_av1_get/store_cdfs()`, film-grain generation helpers, `hantro_reg_write()`, and VPU981 register descriptors from `rockchip_vpu981_regs.h`. Registered as the only codec on `rk3588_vpu981_variant`.

Risks/study notes: this is the most stateful file in the set. Reference bookkeeping and timestamp-based reuse are correctness-critical. Several large subsystems have hidden assumptions: superres math, temporal MV candidate selection, segmentation state reuse via MV buffer, and film grain temporary allocations with a warning-only fallback path. Error unwinding in `init()` returns early without freeing already allocated coherent buffers, so lifetime depends on external teardown discipline.

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu981_regs.h`
Purpose: register/bitfield descriptor header for the Rockchip VPU981 AV1 decoder and its post-processor.

Important symbols/configuration: `AV1_DEC_REG()` builds `struct hantro_reg` descriptors used throughout the AV1 driver. The header defines the control/status bitfields (`av1_dec_e`, `av1_skip_mode`, `av1_ref_frames`, etc.), per-segment/filter/reference fields, scaling/postproc knobs, timeout/bus configuration, and memory-mapped address slots such as `AV1_TILE_OUT_LU`, `AV1_REFERENCE_Y(i)`, `AV1_PROP_TABLE`, and `AV1_PP_OUT_*`.

Dependencies/integration: included by `rockchip_vpu981_hw_av1_dec.c` and `rockchip_vpu_hw.c`. It depends on `hantro.h` for `struct hantro_reg`.

Risks/study notes: this header is the hardware contract for the VPU981 path. Because most fields are encoded as `struct hantro_reg`, mistakes are less about raw offsets and more about choosing the wrong descriptor or width. Postproc and core decode registers share the same namespace, so sequencing matters.

## `sources/bpf-next/drivers/media/platform/verisilicon/rockchip_vpu_hw.c`
Purpose: SoC integration layer for Rockchip/VeriSilicon Hantro variants. It declares supported pixel/codec formats, IRQ handlers, reset/init helpers, codec-op tables, clock names, and final `struct hantro_variant` instances.

Important symbols/configuration: the format tables (`rockchip_vpu_enc_fmts`, `*_dec_fmts`, `*_postproc_fmts`) define user-visible V4L2 capabilities, frame-size limits, and special flags like `match_depth`, `postprocessed`, `header_size`, and `max_depth`. IRQ handlers convert hardware interrupt bits into `VB2_BUF_STATE_DONE/ERROR` and clear/register-reset the engine. Reset helpers differ per block (`rk3066_vpu_dec_reset`, `rockchip_vpu2_dec_reset`, encoder resets). Codec-op tables bind modes to concrete `run/reset/init/exit/done` callbacks for each generation. Variant structs (`rk3036_vpu_variant`, `rk3399_vpu_variant`, `rk3588_vpu981_variant`, etc.) are the integration outputs consumed elsewhere.

Dependencies/integration: depends on generic Hantro core types, G1/H1/VPU2/VPU981 register headers, and all codec-specific run functions seen in sibling files. This file is the bridge from platform probe/match data to codec execution.

Risks/study notes: capability exposure is policy-heavy; e.g. RK3399 intentionally omits H.264 decode despite codec ops existing. Variant tables must keep format lists, codec bitmasks, IRQ topology, and callbacks aligned. The VPU981 path is decode-only and uses different register semantics than older blocks.

## `sources/bpf-next/drivers/media/platform/verisilicon/sama5d4_vdec_hw.c`
Purpose: minimal variant description for the SAMA5D4 Hantro VDEC block.

Important symbols/configuration: `sama5d4_vdec_fmts` exposes NV12 plus stateless MPEG-2/VP8/H.264 decode at HD-limited dimensions; `sama5d4_vdec_postproc_fmts` exposes YUYV postprocessed output. `sama5d4_vdec_codec_ops` maps all three codecs to generic G1 decode/init/exit/reset routines. `sama5d4_vdec_variant` packages formats, postproc ops, IRQ list, clock names, and codec mask.

Dependencies/integration: pure integration file; depends on generic Hantro G1 helpers and is consumed by platform matching code elsewhere.

Risks/study notes: no custom reset/init/IRQ logic beyond generic G1. The file is small but defines the entire advertised hardware capability surface for this platform.

## `sources/bpf-next/drivers/media/platform/verisilicon/stm32mp25_vpu_hw.c`
Purpose: STM32MP25 platform wiring for separate VDEC and VENC Hantro blocks.

Important symbols/configuration: `stm32mp25_vdec_fmts` exposes NV12 plus VP8/H.264 decode; `stm32mp25_venc_fmts` exposes common raw YUV inputs and JPEG output up to 4K. `stm32mp25_venc_irq()` handles H1 encoder interrupts by acknowledging only `H1_REG_INTERRUPT_BIT`. `stm32mp25_venc_reset()` uses `reset_control_reset(vpu->resets)` instead of register-level soft reset. Codec-op tables bind decode to generic G1 helpers and encode to generic H1 JPEG helpers. Two separate `hantro_variant` objects model decoder vs encoder devices.

Dependencies/integration: uses Hantro core, H1 register definitions, and reset-controller infrastructure. Consumed as platform variant metadata.

Risks/study notes: unlike Rockchip files, this one splits decode and encode into separate variants/devices. There is no MPEG-2 support exposed. Reset behavior depends entirely on external reset lines.

## `sources/bpf-next/drivers/media/platform/verisilicon/sunxi_vpu_hw.c`
Purpose: Allwinner sunxi Hantro G2 integration for VP9 decode plus postprocessing.

Important symbols/configuration: format tables expose tiled NV12/P010 decode outputs (`*_4L4`) and linear NV12/P010 postprocessed outputs, all with 32-pixel granularity and UHD limits. `sunxi_vpu_hw_init()` forces the module clock to 300 MHz. `sunxi_vpu_reset()` uses reset-controller reset. `sunxi_vpu_codec_ops` binds `HANTRO_MODE_VP9_DEC` to G2 VP9 run/done/init/exit hooks. The final variant enables `double_buffer`, `legacy_regs`, and `late_postproc`.

Dependencies/integration: depends on Hantro G2 VP9 core and platform reset/clock infrastructure.

Risks/study notes: the extra variant flags are the key integration detail; they alter core behavior beyond simple codec selection. No other codecs are exposed here.

## `sources/bpf-next/drivers/media/platform/via/Kconfig`
Purpose: Kconfig entry for the VIA Chrome9 camera controller driver.

Important symbols/configuration: `VIDEO_VIA_CAMERA` is tristate, depends on `V4L_PLATFORM_DRIVERS`, `FB_VIA`, and `VIDEO_DEV`, and selects `VIDEOBUF2_DMA_SG` plus `VIDEO_OV7670` when camera sensors are enabled.

Dependencies/integration: this is the build-time gate for `via-camera.o`; it documents the expected sensor (`ov7670`) and framebuffer dependency (`viafb`).

Risks/study notes: the dependency on `FB_VIA` means the camera driver is tightly coupled to the VIA framebuffer stack rather than a standalone media device.

## `sources/bpf-next/drivers/media/platform/via/Makefile`
Purpose: build rule for the VIA camera driver.

Important symbols/configuration: `obj-$(CONFIG_VIDEO_VIA_CAMERA) += via-camera.o` directly ties the single object to the Kconfig symbol.

Dependencies/integration: standard kernel kbuild glue; no extra sub-objects or generated sources.

Risks/study notes: none in code terms; the simplicity confirms `via-camera.c` is the whole driver in this directory subset.

## `sources/bpf-next/drivers/media/platform/via/via-camera.c`
Purpose: complete driver for the VIA Chrome integrated camera controller, built around a platform device, a framebuffer-backed capture engine, and an OV7670 sensor subdevice.

Important symbols/configuration: `struct via_camera` owns V4L2 device state, sensor/power GPIOs, framebuffer-resident capture buffers, formats, and vb2 queueing. Module parameters `flip_image` and `override_serial` affect sensor orientation and OLPC serial-port conflict handling. Sensor lifecycle is handled by `via_sensor_power_*()` and `viacam_configure_sensor()`. Hardware control is via MMIO helpers and register programming in `viacam_ctlr_cbufs()`, `viacam_set_scale()`, `viacam_ctlr_image()`, and engine start/stop helpers. Capture completion uses a threaded IRQ: `viacam_quick_irq()` acks/wakes, `viacam_irq()` copies from framebuffer capture buffers into queued VB2 scatter-gather memory via `viafb_dma_copy_out_sg()`. V4L2 ops cover format negotiation, buffer streaming, frame sizes/intervals, and input selection. `viacam_probe()` wires the sensor, IRQ, vb2 queue, and video device; PM hooks restart the engine across suspend/resume.

Dependencies/integration: tightly coupled to `viafb`/`via-core` infrastructure, OV7670 sensor support, GPIO descriptors, V4L2 subdev APIs, and VB2 DMA-SG. The driver uses framebuffer memory as the hardware capture backing store instead of direct VB2 DMA addresses.

Risks/study notes: the design is explicitly OLPC/VIA-specific, including GPIO names, serial-port mux conflict logic, and hard-coded VGA sensor operation with controller downscaling. The single global `via_cam_info` is a deliberate singleton hack. IRQ completion copies captured data rather than zero-copy exporting it, so performance and latency depend on framebuffer-to-SG copy cost. The probe path overwrites `ret` after `vb2_queue_init(vq)` without checking it, which is a visible robustness issue.
