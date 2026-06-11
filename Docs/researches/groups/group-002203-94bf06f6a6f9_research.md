## `sources/bpf-next/drivers/media/platform/renesas/rcar_fdp1.c`
- Purpose: V4L2 mem2mem driver for the Renesas FDP1 block, handling format conversion and field-based deinterlacing with hardware job pipelining.
- Important symbols: `struct fdp1_fmt`/`fdp1_formats[]` define supported RGB/YUV formats and hardware swap bits; `struct fdp1_ctx`, `fdp1_job`, `fdp1_field_buffer` model per-open state, deinterlace history, and queued HW work; large register/mode macro set drives RPF/WPF/IPC programming.
- Core flow: source `vb2` buffers are split into one or two fields in `fdp1_buf_prepare_field()`, staged in `fields_queue`, turned into `fdp1_job`s by `fdp1_prepare_job()`, programmed by `fdp1_configure_*()`, then completed from IRQ via `device_frame_end()`.
- Dependencies/integration: tightly coupled to V4L2 mem2mem, `videobuf2-dma-contig`, runtime PM, and optional `rcar_fcp`; format negotiation mirrors V4L2 queue semantics and propagates output-queue colorspace/geometry into capture.
- Risks: several paths are stateful and lock-heavy; correctness depends on `previous/active/next` field bookkeeping and `ctx->sequence`; adaptive mode allocates shared motion-mask DMA memory only on streamon; abort/stop paths have multiple queue drains and are easy regression points.
- Study notes: focus on `fdp1_set_format()` and field splitting first, then `fdp1_prepare_job()`/`fdp1_device_process()`/IRQ completion as the execution spine; LUT programming and IPC constants are static hardware setup, not policy logic.

## `sources/bpf-next/drivers/media/platform/renesas/rcar_jpu.c`
- Purpose: V4L2 mem2mem JPEG encoder/decoder for Renesas JPU, exposing separate encoder and decoder video nodes over one shared hardware block.
- Important symbols: `struct jpu_fmt`/`jpu_formats[]` describe JPEG and NV12/NV16 layouts; `jpeg_hdrs`, quantization/Huffman tables, and `jpu_generate_hdr()` build encoder output headers; `jpu_parse_hdr()` validates decoder input and extracts width/height/subsampling.
- Core flow: format negotiation is split by `ctx->encoder`; `jpu_device_run()` configures either encode or decode register sets, starts the job, and `jpu_irq_handler()` finalizes buffers, computes JPEG payload size on encode, and resets hardware after completion.
- Dependencies/integration: uses V4L2 mem2mem, `videobuf2-dma-contig`, clock/reset-less runtime via explicit `clk_prepare_enable()`, and JPEG helper constants from `media/jpeg.h`.
- Risks: decode path trusts lightweight header parsing before queueing; encode/decode share one `jpu->curr` and one hardware engine, so ordering and IRQ cleanup are central; open/release clock reference counting must stay matched. `jpu_open()` rollback visibly skips `v4l2_m2m_ctx_release()` on failure after context init.
- Study notes: read `__jpu_try_fmt()` for queue contract, then `jpu_buf_queue()` for decoder validation, then `jpu_device_run()` and `jpu_irq_handler()` for hardware protocol.

## `sources/bpf-next/drivers/media/platform/renesas/renesas-ceu.c`
- Purpose: capture-only V4L2 driver for the Renesas CEU camera interface, bridging an async-discovered parallel sensor subdevice to a DMA capture node.
- Important symbols: `struct ceu_device` owns async-subdev state, capture queue, active buffer, and current pixel format; `struct ceu_mbus_fmt` maps sensor bus codes to CEU ordering bits; `ceu_fmt_list[]` enumerates CEU output layouts.
- Core flow: async notifier binds camera subdevices, `ceu_init_mbus_fmt()` chooses a YUYV-family media-bus input the CEU can consume, `ceu_set_fmt()` configures sensor and local format, `ceu_start_streaming()` arms CEU + sensor, and `ceu_irq()` rotates buffers frame by frame.
- Dependencies/integration: uses V4L2 async subdev framework, `vb2_dma_contig`, runtime PM, DT graph or platform-data sensor description, and subdev pad operations for format/frame-size/frame-interval negotiation.
- Risks: no scaler support, so format/path relies on sensor accepting requested size; IRQ error handling returns active and queued buffers but leaves capture-list traversal under lock; `ceu_start_streaming()` error unwinding appears to mark `ceudev->active` repeatedly inside the queued-buffer loop instead of each queued buffer.
- Study notes: the main design split is “sensor media-bus format” vs “CEU memory format”; start with `ceu_init_mbus_fmt()`, `__ceu_try_fmt()`, `ceu_hw_config()`, then IRQ-driven buffer turnover.

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/Kconfig`
- Purpose: build-time configuration for the RZ/G2L-family CSI-2 receiver and CRU capture drivers.
- Important symbols: `VIDEO_RZG2L_CSI2` and `VIDEO_RZG2L_CRU`.
- Dependencies/config: both require `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `OF`, and Renesas arch or `COMPILE_TEST`; CSI-2 selects `RESET_CONTROLLER`, `MEDIA_CONTROLLER`, `V4L2_FWNODE`, subdev API; CRU selects `VIDEOBUF2_DMA_CONTIG` and media-controller pieces.
- Integration role: CSI-2 is a subdevice bridge, CRU is the capture endpoint; Kconfig keeps them separable but aligned around MC/subdev infrastructure.
- Risks/study notes: nothing runtime here, but the split implies the CRU can probe without bundling the CSI-2 object file, relying on async graph binding at runtime.

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/Makefile`
- Purpose: object composition for the RZ/G2L media drivers.
- Important symbols: `obj-$(CONFIG_VIDEO_RZG2L_CSI2) += rzg2l-csi2.o`; `rzg2l-cru-objs = rzg2l-core.o rzg2l-ip.o rzg2l-video.o`.
- Integration role: CRU is a multi-object module split into core probing/media graph, IP subdevice, and video/DMA logic; CSI-2 is a standalone module.
- Study notes: file split mirrors architectural layers, so follow the same order when reading.

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-core.c`
- Purpose: top-level CRU probe/remove path, SoC-specific register map selection, media-device setup, and async binding to upstream CSI-2.
- Important symbols: `struct rzg2l_cru_info` instances (`rzg2l_cru_info`, `rzg3e_cru_info`) carry register offsets, max dimensions, IRQ handlers, and interrupt/FIFO callbacks; notifier callbacks bind `cru->csi.subdev` and create immutable media links.
- Dependencies/integration: depends on DMA/video/IP helpers declared in `rzg2l-cru.h`; uses MC + async notifier frameworks, runtime PM, reset/clock handles, and OF graph endpoint 1/0 as the CSI-2 input.
- Risks: media registration is staged across notifier completion, so failures after partial registration can leave multiple subsystems to unwind; `rzg2l_cru_mc_parse_of()` returns `0` when no endpoint exists, meaning probe can continue without an upstream link until later logic notices it.
- Study notes: this file defines the device topology more than the streaming logic; understand it alongside `rzg2l-cru.h` before reading DMA/video code.

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-cru-regs.h`
- Purpose: common symbolic register/bit definitions and logical register indices used by both RZ/G2L and RZ/G3E CRU variants.
- Important symbols: logical enum `rzg2l_cru_common_regs`, access helpers like `AMnMBxADDRL/H(x)`, interrupt bits (`CRUnIE_EFE`, `CRUnIE2_FSxE/FExE`), image conversion bits (`ICnMC_*`, `ICnDMR_YCMODE_UYVY`).
- Integration role: the `.regs` arrays in `rzg2l-core.c` translate enum indices to SoC-specific offsets, letting `rzg2l-video.c` stay mostly variant-agnostic.
- Risks/study notes: the enum-to-offset indirection is central; any missing entry in a SoC `.regs` table becomes a runtime WARN via `rzg2l_cru_write/read()`.

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-cru.h`
- Purpose: shared CRU types, public helper prototypes, and device-wide state definition.
- Important symbols: `struct rzg2l_cru_dev` aggregates reset/clock handles, media graph members, DMA queues, scratch buffer, buffer-slot tracking, and active `v4l2_pix_format`; `struct rzg2l_cru_ip_format` maps mbus codes to CSI-2 datatype, V4L2 pixel format, and `ICnDMR` settings.
- Dependencies/integration: ties together core/IP/video files and exposes variant hooks in `struct rzg2l_cru_info`.
- Risks: `buf_addr` is sized with `RZG2L_CRU_HW_BUFFER_DEFAULT`, while queueing logic elsewhere can use `num_buf`/`RZG2L_CRU_HW_BUFFER_MAX`; this makes buffer-count assumptions worth checking in unseen callers.
- Study notes: this header is the architecture map for the CRU subset; read it before the `.c` files.

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-csi2.c`
- Purpose: V4L2 subdevice driver for the Renesas RZ/G2L-family MIPI CSI-2 receiver, including D-PHY and link programming.
- Important symbols: `struct rzg2l_csi2_info` abstracts SoC-specific D-PHY behavior; `rzg2l_csi2_formats[]` lists supported sink/source mbus codes; `rzg2l_csi2_global_timings[]` and `rzv2h_s_hssettlectl[]` map lane rate to timing register values.
- Core flow: DT parsing discovers remote sensor and lane count; `pre_streamon` enables D-PHY, `s_stream(1)` powers the block, configures MIPI link + resets, then forwards stream-on to the remote source; `s_stream(0)` unwinds in reverse.
- Dependencies/integration: upstream in the media graph from CRU; relies on remote subdev `get_frame_desc`/`link_freq`, runtime PM, resets, and clocks.
- Risks: bandwidth calculation depends on remote link-frequency control support; stream sequencing is split across `pre_streamon`, `s_stream`, and `post_streamoff`, so failure handling is subtle; immutable link creation assumes the remote source sink pad index equals `RZG2L_CSI2_SINK`.
- Study notes: key reading path is `rzg2l_csi2_calc_mbps()` -> D-PHY enable -> `rzg2l_csi2_mipi_link_enable()` -> `rzg2l_csi2_s_stream()`.

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-ip.c`
- Purpose: internal CRU image-processing subdevice, modeling the CRU’s sink/source pad format space and coordinating upstream pre/post-stream callbacks with CRU DMA start/stop.
- Important symbols: `rzg2l_cru_ip_formats[]` maps incoming CSI-2 media-bus codes to output V4L2 formats, CSI-2 datatypes, and YUV/raw classification; helpers `*_code_to_fmt`, `*_format_to_fmt`, `*_index_to_fmt` support both negotiation and capture-node format enumeration.
- Dependencies/integration: sits between CSI-2 and the CRU video node; registered dynamically from `rzg2l-core.c`; calls `rzg2l_cru_start_image_processing()`/`stop_image_processing()` from `rzg2l-video.c`.
- Risks: `rzg2l_cru_ip_get_src_fmt()` returns a `v4l2_mbus_framefmt *` after unlocking the subdev state, which looks lifetime-unsafe; stream-on order deliberately uses remote `pre_streamon`, then CRU start, then remote `s_stream`, so regressions here can deadlock startup.
- Study notes: this file is mostly format policy and stream sequencing glue, not buffer management.

## `sources/bpf-next/drivers/media/platform/renesas/rzg2l-cru/rzg2l-video.c`
- Purpose: CRU DMA engine, V4L2 video node, buffer queueing, IRQ completion, and image-conversion programming.
- Important symbols: register access wrappers use enum-indexed offsets from `rzg2l-cru-regs.h`; `queue_buf[]` tracks which userspace buffer is assigned to each hardware memory bank; `scratch`/`scratch_phys` provide a drop-frame fallback when no queued buffer exists.
- Core flow: `rzg2l_cru_start_streaming_vq()` powers hardware, allocates scratch DMA, and starts the upstream pipeline; `rzg2l_cru_start_image_processing()` initializes CRU registers and AXI/image-conversion state; IRQ handlers (`rzg2l_cru_irq`, `rzg3e_cru_irq`) retire the completed slot and refill it from `buf_list`.
- Dependencies/integration: depends on IP subdev active format, CSI-2 frame descriptors for virtual channel selection, vb2 contiguous DMA, runtime PM, media pipeline start/stop, and SoC hooks in `cru->info`.
- Risks: state machine spans userspace queueing, media pipeline calls, CRU IRQs, and scratch-buffer fallback; stopping waits on FIFO/AXI drain with short retry loops; `rzg2l_cru_get_virtual_channel()` and `rzg2l_cru_ip_get_src_fmt()` both depend on remote/subdev state correctness.
- Study notes: start with `rzg2l_cru_dma_register()` and `rzg2l_cru_start_streaming_vq()`, then trace slot lifecycle through `rzg2l_cru_fill_hw_slot()` and the IRQ handler for the chosen SoC.

## `sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/Kconfig`
- Purpose: build-time symbol for the Renesas RZ/V2H(P) Input Video Control block driver.
- Important symbols: `VIDEO_RZV2H_IVC`.
- Dependencies/config: requires platform V4L drivers, V4L2 core, Renesas arch or `COMPILE_TEST`, `OF`, and `PM`; selects DMA-contig vb2, media controller, and subdev API.
- Integration role: indicates this driver is MC/subdev-based and power-managed, matching the source layout.
- Study notes: the help text and selects imply a capture pipeline with both subdevice and video-node pieces, consistent with the `Makefile`.

## `sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/Makefile`
- Purpose: object composition for the RZ/V2H IVC module.
- Important symbols: `rzv2h-ivc-y := rzv2h-ivc-dev.o rzv2h-ivc-subdev.o rzv2h-ivc-video.o`.
- Integration role: splits the driver into device/PM/IRQ setup, subdevice logic, and video queue logic; only `rzv2h-ivc-dev.c` is visible here.
- Study notes: missing companion files likely own the buffer-transfer helpers called from `rzv2h-ivc-dev.c`.

## `sources/bpf-next/drivers/media/platform/renesas/rzv2h-ivc/rzv2h-ivc-dev.c`
- Purpose: core device-management file for the RZ/V2H(P) IVC block: resource acquisition, runtime PM, global register setup, IRQ handling, and platform-driver glue.
- Important symbols: `rzv2h_ivc_get_hardware_resources()` bulk-acquires three clocks and matching optional shared resets; `rzv2h_ivc_global_config()` forces single-exposure, single-context SW/HW mode and enables frame-end interrupt; ISR uses `ivc->vvalid_ifp` as a two-stage interrupt countdown.
- Dependencies/integration: depends on declarations in `rzv2h-ivc.h` and unseen helpers such as `rzv2h_ivc_buffer_done()`, `rzv2h_ivc_transfer_buffer()`, `rzv2h_ivc_initialise_subdevice()`, and video teardown helpers; runtime PM requests/frees IRQ in resume/suspend rather than at probe time.
- Risks: interrupt semantics are stateful and assume exactly two events per frame transfer; runtime suspend asserts resets before freeing IRQ, so sequencing bugs could be painful; removal only calls subdevice/video deinit, with PM disable handled indirectly.
- Study notes: the visible logic is about hardware lifecycle, not queue policy. Read this as the control-plane companion to unseen subdevice/video data-plane files.
