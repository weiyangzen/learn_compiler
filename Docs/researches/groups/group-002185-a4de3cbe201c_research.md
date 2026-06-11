## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpu-enc.c`
- V4L2 mem2mem encoder front-end for Wave5: defines supported raw/codec formats, V4L2 ioctl/vb2/m2m hooks, control handling, stream lifecycle, and per-frame encode submission/completion.
- Key symbols: `enc_frmsize`, `enc_fmt_list`, `switch_state()`, `start_encode()`, `wave5_vpu_enc_finish_encode()`, `wave5_set_enc_openparam()`, `initialize_sequence()`, `prepare_fb()`, `wave5_vpu_enc_device_run()`, `wave5_vpu_open_enc()`.
- Dependencies: V4L2 mem2mem/vb2 DMA-contig APIs, runtime PM, helper functions from `wave5-helper.h`, firmware-facing wrappers from `wave5-vpuapi.*`, and backend commands from `wave5.h`.
- Integration role: translates userspace format/crop/rate/codec controls into `vpu_instance` fields and `enc_open_param`/`enc_param`; manages source/destination buffer ownership across firmware queueing and completion IRQs.
- Visible risks: `wave5_vpu_enc_enum_framesizes()` always returns codec step sizes even for raw formats; `V4L2_CID_HFLIP`/`VFLIP` use `|=` so flip bits can accumulate and may not clear cleanly; `prepare_fb()` frees encode framebuffers via `wave5_vpu_dec_reset_framebuffer()`, which works only because storage is shared and naming is misleading.
- Study notes: the critical path is `start_streaming(output)->enc_open`, then when both queues stream `initialize_sequence()->prepare_fb()->PIC_RUN`; per-frame completion matches source buffers by firmware-returned `enc_src_idx`, not by ready queue position.

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpu.c`
- Platform driver for the Wave5 VPU block: probes MMIO/IRQ/clocks/resets, registers V4L2 devices, loads firmware, and drives IRQ or polling-based completion dispatch.
- Key symbols: `struct wave5_match_data`, `wave5_vpu_wait_interrupt()`, `wave5_vpu_handle_irq()`, `wave5_vpu_irq_thread()`, `wave5_vpu_load_firmware()`, `wave5_vpu_probe()`, `wave5_vpu_remove()`, runtime PM callbacks.
- Dependencies: platform driver core, firmware loader, bulk clocks, resets, V4L2 registration, VDI register access, encoder/decoder registration entry points.
- Integration role: owns global `struct vpu_device`, instance list, IRQ work/polling thread, and product-specific match data (`ti,j721s2-wave521c` with both encode/decode enabled).
- Visible risks: cleanup labels are delicate and mixed between IRQ/polling cases; runtime resume calls `wave5_vpu_sleep_wake(..., false, ...)` before clock enable, which is order-sensitive; probe registers encoder/decoder devices before firmware load, so user-visible nodes exist briefly before firmware init succeeds.
- Study notes: IRQ path is two-stage: hard IRQ acknowledges hardware and queues per-instance status into kfifo, threaded/poll worker invokes `inst->ops->finish_process`.

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpu.h`
- Small public driver header for V4L2-facing Wave5 types and helpers.
- Key symbols: `struct vpu_src_buffer`, `struct vpu_dst_buffer`, `enum vpu_fmt_type`, `struct vpu_format`, inline converters `file_to_vpu_inst()` / `wave5_ctrl_to_vpu_inst()`, `wave5_vpu_both_queues_are_streaming()`.
- Dependencies: V4L2 control/ioctl/event/fh/vb2 headers plus Wave5 config/API headers.
- Integration role: gives encoder/decoder front-ends shared container conversions and format metadata abstractions without exposing backend register details.
- Visible risks: source/destination private buffer wrappers are defined here but are not used in the shown encoder file; that can complicate reasoning about actual buffer ownership if other files mix raw `vb2_v4l2_buffer` and wrapped buffers.
- Study notes: this header is the thin bridge between generic V4L2 plumbing and the larger `vpu_instance`/`vpu_device` model defined in `wave5-vpuapi.h`.

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpuapi.c`
- Mid-layer firmware wrapper library: serializes hardware access with `hw_lock`, validates parameters, tracks stream/framebuffer state, and delegates actual register/command programming to backend routines in `wave5.h`.
- Key symbols: `wave5_vpu_init_with_bitcode()`, `wave5_vpu_flush_instance()`, decoder open/close/seq/frame APIs, encoder open/close/seq/frame APIs, `wave5_vpu_enc_give_command()`, `wave5_vpu_dec_give_command()`.
- Dependencies: runtime PM, delay/bug helpers, `wave5-vpuapi.h`, register defs, and backend functions such as `wave5_vpu_encode()`, `wave5_vpu_enc_get_result()`, `wave5_vpu_dec_get_result()`.
- Integration role: normalizes instance lifecycle for front-end files; stores open params and output metadata in `codec_info`, manages `pts_map`, stream pointers, auxiliary buffer freeing, and queue status reporting.
- Visible risks: `wave5_vpu_enc_close()` has apparent PM reference leaks on several error paths because it calls `pm_runtime_resume_and_get()` where a `put` would be expected; encoder `pts_map` is indexed by `src_idx` with fixed size 32, so correctness depends on queue index bounds matching hardware assumptions.
- Study notes: this file is where front-end state becomes firmware state; for encoder, the important sequence is `enc_open -> issue_seq_init -> complete_seq_init -> register_frame_buffer -> start_one_frame -> get_output_info -> enc_close`.

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpuapi.h`
- Core API/type header for the Wave5 stack: instance/device structures, codec enums, buffer/frame metadata, encoder/decoder parameter structs, and exported wrapper prototypes.
- Key symbols: `enum vpu_instance_state`, `enum wave_std`, `struct frame_buffer`, `struct dec_output_info`, `struct enc_wave_param`, `struct enc_open_param`, `struct enc_output_info`, `struct vpu_device`, `struct vpu_instance`.
- Dependencies: kernel kfifo/idr/genalloc, V4L2 device/m2m/control headers, error/config/VDI headers.
- Integration role: shared contract across platform driver, encoder/decoder front-ends, and backend register programming code; most ABI-relevant sizing/alignment rules live here.
- Visible risks: `vpu_instance` carries many mutable fields updated across ioctl, streaming, IRQ, and PM paths, but only some have dedicated locks; comment says `state_spinlock` protects state, yet shown code mostly updates `state` without using it.
- Study notes: read this header first when mapping field ownership; encoder-specific state sits partly in top-level `vpu_instance` and partly in `codec_info->enc_info`.

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpuconfig.h`
- Product configuration constants for Wave5 silicon variants, work buffer sizes, default/min/max dimensions, command queue depths, and timeouts.
- Key symbols: product codes (`WAVE515_CODE`, `WAVE521C_CODE`, etc.), `PRODUCT_CODE_W_SERIES`, `W5_*ENC*` and `W5_*DEC*` picture constraints, `VPU_ENC_TIMEOUT`, `WAVE521_COMMAND_QUEUE_DEPTH`, common/temp buffer sizes.
- Dependencies: used broadly by platform, API, and front-end code.
- Integration role: central source of hardware limits and sizing formulas that shape format negotiation and auxiliary allocation.
- Visible risks: several comments use `//` style and product-specific assumptions; `WAVE521_COMMAND_QUEUE_DEPTH` directly feeds minimum source buffer count, so wrong values would surface as userspace queueing requirements.
- Study notes: for encoder behavior, the important constants are default size `416x240`, min `256x128`, raw step `32x16`, codec step `8x8`, and timeout `60000ms`.

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpuerror.h`
- Error and warning code catalog for Wave5 firmware/system/codec reporting.
- Key symbols: common system errors like `WAVE5_SYSERR_QUEUEING_FAIL`, `WAVE5_SYSERR_VPU_STILL_RUNNING`, decoder syntax/spec errors for HEVC/AVC, and encoder warning `WAVE5_ETCWARN_FORCED_SPLIT_BY_CU8X8`.
- Dependencies: consumed by API/front-end code for retry/timeout/error classification.
- Integration role: makes opaque firmware status values actionable in driver control flow, especially close/flush/retry handling.
- Visible risks: encoder-side catalog is sparse compared with decoder-side definitions, so user-visible diagnostics may stay generic even when firmware exposes richer causes elsewhere.
- Study notes: `WAVE5_SYSERR_QUEUEING_FAIL` and `WAVE5_SYSERR_VPU_STILL_RUNNING` are the most operationally important in the shown encoder path.

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5.h`
- Low-level backend interface header for Wave5 register/firmware command implementations.
- Key symbols: endianness and rotation/mirroring constants, bitstream option flags, and prototypes like `wave5_vpu_build_up_enc_param()`, `wave5_vpu_enc_register_framebuffer()`, `wave5_vpu_encode()`, `wave5_vpu_enc_get_result()`.
- Dependencies: consumed by `wave5-vpuapi.c` and likely backend implementation files not shown here.
- Integration role: separates policy/state management from actual hardware command encoding.
- Visible risks: none in logic here, but many correctness-critical behaviors are deferred behind these prototypes, so front-end assumptions depend heavily on unseen backend contracts.
- Study notes: treat this as the boundary where driver research must stop unless backend source is available.

## `sources/bpf-next/drivers/media/platform/imagination/Kconfig`
- Kconfig entry for the Imagination E5010 JPEG encoder driver.
- Key symbols/config: `VIDEO_E5010_JPEG_ENC`, depends on `VIDEO_DEV` and `ARCH_K3 || COMPILE_TEST`, selects DMA-contig, vmalloc, V4L2 mem2mem, and JPEG helper support.
- Dependencies: ties build enablement to V4L2 media stack and K3/compile-test targets.
- Integration role: exposes the driver as module `e5010_jpeg_enc`.
- Visible risks: help text states support for JPEG/MJPEG baseline encoding and YUV422/YUV420 semiplanar formats; visible source only shows `V4L2_PIX_FMT_JPEG` capture and no explicit MJPEG distinction, so feature description is slightly broader than the shown API surface.
- Study notes: this is a straightforward single-driver config with no sub-options.

## `sources/bpf-next/drivers/media/platform/imagination/Makefile`
- Build rules for the Imagination JPEG encoder driver.
- Key symbols/config: `e5010_jpeg_enc-objs := e5010-jpeg-enc-hw.o e5010-jpeg-enc.o`, `obj-$(CONFIG_VIDEO_E5010_JPEG_ENC) += e5010_jpeg_enc.o`.
- Dependencies: Kconfig symbol `CONFIG_VIDEO_E5010_JPEG_ENC`.
- Integration role: links the hardware register helper layer and the V4L2 driver into one module.
- Visible risks: none; object split matches the code organization cleanly.
- Study notes: there is no separate core/platform file beyond `e5010-jpeg-enc.c`.

## `sources/bpf-next/drivers/media/platform/imagination/e5010-core-regs.h`
- Register map and bitfield definitions for the E5010/Jasper core block.
- Key symbols: offsets for ID/revision/interrupt/clock/reset/control/status, input/output addressing and strides, image size, quantization tables, CRC registers, and `JASPER_CORE_BYTE_SIZE`.
- Dependencies: used by `e5010-jpeg-enc-hw.*`.
- Integration role: hardware ABI definition for MMIO programming; every encode operation and interrupt ack in the driver depends on these constants.
- Visible risks: dense macro file with many repeated patterns; a single bad mask/shift would silently corrupt programming, so this header is high-value for register-level review.
- Study notes: the driver writes quantization tables as packed 4-byte words across sequential `JASPER_*_QUANTIZATION_TABLE*` offsets.

## `sources/bpf-next/drivers/media/platform/imagination/e5010-jpeg-enc-hw.c`
- Thin MMIO helper layer for E5010: field writes, busy polling, reset, IRQ status/clear helpers, address/size/stride programming, quantization table writes, and encode start.
- Key symbols: `write_reg_field()`, `write_reg_field_not_busy()`, `e5010_reset()`, `e5010_hw_enable_*()`, `e5010_hw_set_*()`, `e5010_hw_get_output_size()`, `e5010_hw_encode_start()`.
- Dependencies: `readl/writel`, `readl_poll_timeout_atomic`, Jasper/MMU register headers.
- Integration role: centralizes raw register accesses so the higher-level driver can stay mostly V4L2-centric.
- Visible risks: `e5010_hw_enable_manual_clock_gating()` ignores its `enable` argument and always writes `0`; all `*_not_busy` helpers fail if the core never goes idle, so callers must handle partial programming/reset correctly.
- Study notes: `write_reg_field_not_busy()` serializes many register updates on `JASPER_STATUS_CR_JASPER_BUSY_MASK`, which is the main hardware safety check in the shown code.

## `sources/bpf-next/drivers/media/platform/imagination/e5010-jpeg-enc-hw.h`
- Public prototypes for the E5010 MMIO helper layer.
- Key symbols: enable/clear/addr/size/stride/QP/reset/MMU/IRQ helper declarations.
- Dependencies: `e5010-core-regs.h`, `e5010-mmu-regs.h`.
- Integration role: isolates register-level implementation from the V4L2 driver source.
- Visible risks: header reflects the manual clock-gating API bug from the implementation only indirectly; otherwise purely declarative.
- Study notes: use this file to understand the minimal hardware operations exposed upward.

## `sources/bpf-next/drivers/media/platform/imagination/e5010-jpeg-enc.c`
- Full V4L2 mem2mem JPEG encoder driver for E5010: format negotiation, crop handling, JPEG header generation, control handling, queue management, IRQ completion, PM, and platform registration.
- Key symbols: `e5010_formats`, `calculate_qp_tables()`, `update_qp_tables()`, `e5010_jpeg_try_fmt()`, `e5010_s_selection()`, `write_header()`, `e5010_irq()`, `e5010_init_device()`, `e5010_device_run()`, `e5010_probe()`.
- Dependencies: V4L2 mem2mem/vb2 DMA-contig/JPEG helper APIs, runtime PM, IRQ, hardware helpers from `e5010-jpeg-enc-hw.*`, and struct definitions in `e5010-jpeg-enc.h`.
- Integration role: exposes one `/dev/video*` M2M node; programs source addresses, crop offsets, strides, subsampling, chroma order, destination buffer, then prepends software-generated JPEG headers to hardware entropy output.
- Visible risks: `calculate_qp_tables()` calls `clamp(val, 1, 255)` without assigning the result, so QP values are not actually clamped; `e5010_irq()` can complete the same buffers twice if both output-address-error and picture-done IRQ bits are set; `e5010_s_selection()` overflow adjustment math appears wrong for width/top correction; header injection in `buf_finish` assumes a CPU-accessible destination mapping.
- Study notes: data flow is unusual: hardware writes compressed payload starting at `dst + HEADER_SIZE`, then `buf_finish` writes the JPEG header into the front of the same capture buffer after completion.

## `sources/bpf-next/drivers/media/platform/imagination/e5010-jpeg-enc.h`
- Shared driver header for E5010 context/device/format definitions and JPEG constants.
- Key symbols: `HEADER_SIZE`, dimension limits/defaults, JPEG marker constants, `struct e5010_q_data`, `struct e5010_dev`, `struct e5010_context`, `struct e5010_fmt`, `to_e5010_context()`, chroma-order and subsampling enums.
- Dependencies: V4L2 ctrl/device/fh headers.
- Integration role: defines the per-instance state model used by ioctl, queue, IRQ, and PM code; also hardcodes header/QP-table related constants that shape userspace-visible buffer sizing.
- Visible risks: `HEADER_SIZE` is a fixed constant, so header generation logic and payload accounting depend on it staying consistent with emitted marker data; `JPEG_MAX_BYTES_PER_PIXEL` is used for conservative capture buffer sizing and directly affects memory pressure.
- Study notes: the important fields to track during execution are `out_queue`/`cap_queue`, `quality`, `update_qp`, and `last_context_run` in `e5010_dev`, which gates whether quant tables are reprogrammed.
