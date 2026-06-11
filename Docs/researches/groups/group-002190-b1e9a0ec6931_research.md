## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec/vdec_vp9_req_lat_if.c`
- Purpose: stateless VP9 decoder backend for MediaTek’s request API path, supporting both pure single-core decode and split LAT/Core pipelines. It owns the VP9 ABI-facing structs copied into shared VSI memory, working-buffer sizing, frame-context/probability maintenance, and per-frame setup/update logic.
- Important symbols/configuration: `vdec_vp9_slice_instance` is the central per-context state; `vdec_vp9_slice_vsi` is the firmware/shared-memory contract; `vdec_vp9_slice_pfc` carries per-frame context from LAT to CORE. Buffer constants (`VP9_TILE_BUF_SIZE`, `VP9_PROB_BUF_SIZE`, `VP9_COUNTS_BUF_SIZE`) and resolution tiers drive allocation. `dirty[4]` plus `frame_ctx[4]` track VP9 frame contexts.
- Dependencies: V4L2 stateless VP9 controls/types (`v4l2_ctrl_vp9_frame`, `v4l2_vp9_frame_context`, `v4l2_vp9_frame_symbol_counts`), MediaTek decoder/VPU/message-queue helpers, DMA-contig vb2 helpers, firmware DM-address mapping, and IRQ wait helpers.
- Integration role: `vdec_vp9_slice_lat_if` exports the decoder ops used by `vdec_if_init()`. `decode()` dispatches to `vdec_vp9_slice_single_decode()` or `vdec_vp9_slice_lat_decode()` based on hardware arch; LAT output is queued into `vdec_msg_queue`, and `vdec_vp9_slice_core_decode()` consumes it asynchronously for CORE hardware.
- Risks: this file is ABI-sensitive. Many structs are firmware wire formats, so field order/size/padding changes would break decoding. Tile parsing trusts bitstream header sizes and hand-parses tile lengths; malformed sizes can trigger `-EINVAL`. Counts/probability mapping is subtle and easy to regress because it bridges old firmware layouts to newer kernel VP9 helper layouts. Flush/buffer-lifetime comments imply race sensitivity between LAT/Core when reallocating working buffers.
- Study notes: follow the control flow `setup_* -> vpu_dec_start/core -> vsi_from_remote -> update_*`. The VP9 adaptation path is split between firmware-produced `prob/counts` buffers and kernel-side `v4l2_vp9_adapt_*()` helpers. The default frame context is global and mutex-protected across instances.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_drv_base.h`
- Purpose: defines the abstract decoder backend interface `struct vdec_common_if`.
- Important symbols/configuration: function pointers `init`, `decode`, `get_param`, `deinit`; this is the contract all codec-specific decoder backends implement.
- Dependencies: uses `struct mtk_vcodec_dec_ctx`, `struct mtk_vcodec_mem`, `struct vdec_fb`, and `enum vdec_get_param_type` from decoder-side headers.
- Integration role: `vdec_drv_if.c` selects one `vdec_common_if` implementation per codec and routes public decode calls through it.
- Risks: interface changes ripple across all decoder implementations and their call sites.
- Study notes: this is the decoder counterpart to encoder-side `venc_common_if`.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_drv_if.c`
- Purpose: codec-agnostic decoder dispatch layer between the V4L2 context and codec-specific backends.
- Important symbols/configuration: `vdec_if_init()` selects `ctx->dec_if` by input FOURCC and hardware architecture; `vdec_if_decode()` enforces DMA alignment requirements; `vdec_if_get_param()` serializes queries with `mtk_vdec_lock`; `vdec_if_deinit()` wraps backend teardown with hardware enable/disable.
- Dependencies: codec-specific exported interfaces such as `vdec_vp9_slice_lat_if`, hardware power helpers, and current-context tracking (`mtk_vcodec_set_curr_ctx`).
- Integration role: this is the narrow public entry point used by the higher decoder driver layer; it hides per-codec implementation details.
- Risks: incorrect FOURCC/hardware selection can bind the wrong backend; decode path requires 64-byte bitstream alignment and 512-byte framebuffer alignment, so callers must match those assumptions.
- Study notes: VP9 stateless (`V4L2_PIX_FMT_VP9_FRAME`) is explicitly wired to the LAT backend while legacy `V4L2_PIX_FMT_VP9` uses a different interface.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_drv_if.h`
- Purpose: public decoder interface/types shared across decoder modules.
- Important symbols/configuration: `enum vdec_fb_status`, `enum vdec_get_param_type`, `struct vdec_fb_node`, and extern declarations for each codec backend interface.
- Dependencies: includes `mtk_vcodec_dec.h` for common decoder types.
- Integration role: defines the ABI between generic decoder glue and codec-specific implementations; `GET_PARAM_*` values are also reused in VPU IPC.
- Risks: comments indicate ownership/lifetime rules for returned buffers; violating them would cause stale buffer use.
- Study notes: keep enum ordering stable where firmware/users depend on numeric values.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_ipi_msg.h`
- Purpose: wire-format definitions for AP<->VPU decoder IPC messages.
- Important symbols/configuration: `enum vdec_ipi_msgid`, generic command/ack headers, init/start/get-param message structs, and ABI-version-aware `inst_id` vs `vpu_inst_addr` fields.
- Dependencies: fixed-width integer types and `enum vdec_get_param_type` semantics.
- Integration role: consumed by `vdec_vpu_if.c` when building/scraping firmware messages.
- Risks: pure ABI header; layout/field changes must stay synchronized with firmware. `codec_type` and `param_type` values are part of the protocol.
- Study notes: ABI v2 switches from raw firmware instance addresses to `inst_id`, which explains branches in decoder VPU helpers.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_msg_queue.c`
- Purpose: shared LAT/Core message-queue implementation for split-hardware decoders.
- Important symbols/configuration: `vdec_msg_queue_qbuf/dqbuf()`, UBE read/write pointer updates, `vdec_msg_queue_init()` allocation of per-lat buffers and general transfer buffer, and `vdec_msg_queue_core_work()` workqueue consumer for core decode.
- Dependencies: mem2mem context, workqueues, wait queues, MediaTek buffer allocators, codec-provided `core_decode_cb_t`.
- Integration role: decoders like VP9 LAT use this as the transport between LAT stage output and CORE stage execution. The queue owns reusable `vdec_lat_buf` objects and keeps per-instance buffer counts.
- Risks: concurrency-heavy code. Queue counts, `status`, and UBE pointers are updated under spinlocks or waitqueues; ordering bugs would corrupt the LAT/Core pipeline. Allocation sizes are codec- and resolution-sensitive but largely static here.
- Study notes: `empty_lat_buf` is a sentinel used to flush/drive core completion. AV1 gets extra `rd_mv_addr` and `tile_addr` allocations; other codecs ignore them.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_msg_queue.h`
- Purpose: declarations and shared structs for LAT/Core decode queueing.
- Important symbols/configuration: `NUM_BUFFER_COUNT` is 3; `struct vdec_lat_buf` carries per-frame aux buffers, metadata, and private codec state; `struct vdec_msg_queue` owns both LAT and CORE queues plus shared UBE addresses.
- Dependencies: VB2 V4L2 buffer types, `mtk_vcodec_mem`, wait queues, workqueues.
- Integration role: codec decoders embed/use `struct vdec_msg_queue` in `mtk_vcodec_dec_ctx` and size `private_data` per codec.
- Risks: field semantics are concurrency-sensitive, especially `is_last_frame`, `status`, and `wdma_*ptr_addr`.
- Study notes: queue context is split by hardware index rather than codec type.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_vpu_if.c`
- Purpose: decoder-side firmware transport wrapper for init/start/core/end/reset/get-param IPC.
- Important symbols/configuration: `handle_init_ack_msg()`, `handle_get_param_msg_ack()`, `vpu_dec_ipi_handler()`, `vcodec_vpu_send_msg()`, and helpers `vpu_dec_*()`. It tracks firmware ABI version and chooses `inst_id` vs instance address.
- Dependencies: decoder IPC message structs, firmware IPI registration/send functions, decoder device context list for validating returned AP instance pointers.
- Integration role: codec decoders call these helpers instead of dealing with raw IPC. It maps returned VPU-side VSI memory into AP virtual space.
- Risks: invalid or stale `ap_inst_addr` is treated as a protocol failure; the check against `ctx_list` is a safety guard. Unsupported firmware ABI versions set `failure` and abort later operations.
- Study notes: this code assumes synchronous request/ack semantics via `mtk_vcodec_fw_ipi_send()` plus shared `failure/signaled` state rather than explicit waits in this file.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/decoder/vdec_vpu_if.h`
- Purpose: declares decoder VPU instance state and exported transport helpers.
- Important symbols/configuration: `struct vdec_vpu_inst` stores message IDs, mapped `vsi`, ABI version/`inst_id`, context pointer, ack state, and framebuffer sizes returned by firmware.
- Dependencies: decoder context type and IPI handler type from common firmware headers.
- Integration role: embedded inside codec-specific decoder instances like VP9.
- Risks: `vsi` points into firmware-shared memory, so consumers must treat it as ABI-coupled shared state.
- Study notes: `fb_sz[]` is only filled through `GET_PARAM_PIC_INFO` ack handling.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/Makefile`
- Purpose: Kbuild manifest for the MediaTek encoder module.
- Important symbols/configuration: builds `mtk-vcodec-enc.o` from the encoder core, PM, driver-if, VPU-if, and codec backends (`venc_h264_if.o`, `venc_vp8_if.o`).
- Dependencies: gated by `CONFIG_VIDEO_MEDIATEK_VCODEC`.
- Integration role: packages the encoder-side stack as one kernel object.
- Risks: missing object entries would silently drop codec support.
- Study notes: only H.264 and VP8 backends are listed in this subset.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc.c`
- Purpose: main V4L2 mem2mem encoder frontend: ioctls, format negotiation, controls, VB2 ops, stream lifecycle, and encode work scheduling.
- Important symbols/configuration: `vidioc_venc_s_ctrl()` maps V4L2 controls into `ctx->enc_params`; `vidioc_try_fmt_out()` clamps/aligned dimensions and plane sizes; `mtk_venc_worker()` performs actual frame encode jobs; `vidioc_encoder_cmd()` implements flush using `empty_flush_buf`; `mtk_vcodec_enc_set_default_params()` seeds queue defaults and colorspace.
- Dependencies: V4L2 mem2mem/VB2 framework, DMA-contig, encoder driver interface (`venc_if_*()`), `mtk_vcodec_enc_ctx` state machine, ordered workqueue owned by device.
- Integration role: this is the userspace-facing encoder logic layered above codec backends. It translates V4L2 semantics into generic `venc_enc_param` / frame-buffer calls.
- Risks: the worker deliberately avoids `dev_mutex` to prevent streamoff deadlocks; that makes state transitions and buffer lifetimes delicate. Flush handling depends on a synthetic zero-payload LAST buffer. Some controls are accepted but lightly validated, and bitrate mode only supports CBR.
- Study notes: H.264 header emission is special-cased: capture buffers may first carry SPS/PPS depending on header mode. Parameter changes are attached to source buffers and applied just before encode.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc.h`
- Purpose: small encoder public header for frontend-level helpers and buffer-private data.
- Important symbols/configuration: IRQ status bit definitions, `struct mtk_video_enc_buf` carrying per-buffer parameter changes, and externs for encoder ioctl/m2m ops.
- Dependencies: V4L2 mem2mem, encoder driver types.
- Integration role: shared between encoder frontend and queue/worker code.
- Risks: `param_change` semantics must match `enum mtk_encode_param`.
- Study notes: the private buffer wrapper is how control changes are deferred to the exact frame they apply to.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_drv.c`
- Purpose: platform driver for the encoder device: probe/remove, file open/release, IRQ handling, firmware load, and per-SoC capability tables.
- Important symbols/configuration: format tables for raw input and compressed capture, `mtk_vcodec_enc_irq_handler()`, `fops_vcodec_open()/release()`, `mtk_vcodec_probe()`, and SoC `mtk_vcodec_enc_pdata` instances matched via DT compatible strings.
- Dependencies: platform resources, PM runtime, MediaTek firmware helpers, mem2mem init, encoder frontend ops, IRQ registers, debugfs.
- Integration role: owns the `mtk_vcodec_enc_dev`, exposes `/dev/video*`, binds DT compatibility to supported formats/bitrate limits/core IDs, and creates the ordered encode workqueue.
- Risks: IRQ handler assumes `curr_ctx` is valid when interrupt fires. Release path explicitly `cancel_work_sync()` to avoid use-after-free; that comment signals a past lifetime bug. Chip capability selection is split across DT and firmware capability bits.
- Study notes: MT8173 exposes separate H.264 and VP8 compatibles; later chips appear H.264-only in this subset.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_drv.h`
- Purpose: core encoder data-model header for device/context/platform data.
- Important symbols/configuration: `struct mtk_vcodec_enc_pdata`, `enum mtk_encode_param`, `struct mtk_enc_params`, `struct mtk_vcodec_enc_ctx`, and `struct mtk_vcodec_enc_dev`; helper macros `MTK_ENC_CTX_IS_EXT` and `MTK_ENC_IOVA_IS_34BIT`.
- Dependencies: common MediaTek codec utility/debug/firmware headers.
- Integration role: central shared type definition for the entire encoder stack.
- Risks: `mtk_vcodec_enc_ctx` mixes V4L2 state, interrupt wait state, work items, and firmware linkage; misuse across threads can race. `uses_ext` and `uses_34bit` materially change the IPC ABI.
- Study notes: encoder contexts keep `vpu_inst` as opaque `void *`; actual typed access happens in VPU helper/backend files.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_pm.c`
- Purpose: encoder power/clock management helpers.
- Important symbols/configuration: `mtk_vcodec_init_enc_clk()` parses `clock-names` from DT and acquires clock handles; `mtk_vcodec_enc_pw_on/off()` wrap runtime PM; `mtk_vcodec_enc_clock_on/off()` enable/disable all encoder clocks in order.
- Dependencies: common PM struct `mtk_vcodec_pm`, Linux clk and runtime PM APIs.
- Integration role: called by probe for clock discovery and around each encode operation by `venc_if_encode()`.
- Risks: partial clock-enable failures roll back previously enabled clocks; callers must pair power and clock transitions correctly.
- Study notes: clock topology is DT-driven rather than hardcoded.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/mtk_vcodec_enc_pm.h`
- Purpose: declarations for encoder PM helpers.
- Important symbols/configuration: prototypes for init/power/clock functions.
- Dependencies: `mtk_vcodec_enc_drv.h`.
- Integration role: shared between encoder frontend, driver, and codec backends.
- Risks: minimal; purely declarative.
- Study notes: power and clock are separate layers in this stack.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc/venc_h264_if.c`
- Purpose: H.264 codec-specific encoder backend implementing `venc_common_if`.
- Important symbols/configuration: `venc_h264_inst` owns hardware base, VPU state, work buffers, PPS buffer, frame counters, and optional 34-bit VSI; `h264_enc_alloc_work_buf()` allocates/copies firmware-described working memory; `h264_encode_header()/frame()` run firmware+hardware encode; `h264_enc_set_param()` updates VPU config and resets counters on GOP/intra changes.
- Dependencies: encoder VPU helpers, encoder PM/IRQ wait helpers, hardware registers (`VENC_PIC_BITSTREAM_BYTE_CNT`), backend-independent `venc_enc_param` and frame types.
- Integration role: chosen by `venc_if_init()` for `V4L2_PIX_FMT_H264`; translates generic encoder params into firmware/VSI config and orchestrates H.264-specific framing such as SPS/PPS prepend mode.
- Risks: several buffers are firmware-owned or partially firmware-backed (`RC_CODE`, `SKIP_FRAME`), so allocation/copy rules are nontrivial. Header prepend inserts filler to 128-byte alignment, which is protocol-sensitive. Profile/level mapping rejects some V4L2 enums.
- Study notes: 34-bit IOVA support swaps to widened VSI/work-buffer structs rather than widening everything globally. Skip-frame encoding bypasses hardware IRQ and copies prebuilt bitstream from firmware memory.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc/venc_vp8_if.c`
- Purpose: VP8 codec-specific encoder backend implementing `venc_common_if`.
- Important symbols/configuration: `venc_vp8_inst`, `vp8_enc_alloc_work_buf()`, `vp8_enc_encode_frame()`, and `vp8_enc_compose_one_frame()`. The compose step prepends the VP8 frame tag (`ac_tag`) plus separately generated bitstream header before payload.
- Dependencies: encoder VPU helpers, IRQ wait helpers, firmware-described work buffers, hardware registers for frame/header sizes.
- Integration role: selected by `venc_if_init()` for `V4L2_PIX_FMT_VP8`; maps generic encode operations onto VP8-specific firmware/hardware behavior.
- Risks: output assembly relies on memmoving payload to make room for header/tag, so bitstream buffer sizing must be sufficient. Temporal scalability is just a mode bit in this subset and must be set before full encoder config. Unlike H.264, all nonzero-sized buffers are AP-allocated.
- Study notes: no separate sequence-header mode here; only frame encoding is exposed.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_drv_base.h`
- Purpose: abstract encoder backend interface definition.
- Important symbols/configuration: `struct venc_common_if` with `init`, `encode`, `set_param`, `deinit`.
- Dependencies: encoder context and generic encoder argument types.
- Integration role: `venc_drv_if.c` dispatches through this interface to H.264 or VP8 implementations.
- Risks: backend signature changes affect all codec backends.
- Study notes: symmetric to decoder-side `vdec_common_if`.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_drv_if.c`
- Purpose: generic encoder dispatch and hardware-power wrapper.
- Important symbols/configuration: `venc_if_init()` chooses H.264 vs VP8 backend by FOURCC; `venc_if_set_param()` serializes backend param updates; `venc_if_encode()` sets `curr_ctx`, powers/clocks hardware, invokes backend encode, then tears power down; `venc_if_deinit()` releases the backend.
- Dependencies: encoder PM helpers, encoder backends, device IRQ/current-context locking.
- Integration role: this is the narrow encoder-side API used by `mtk_vcodec_enc.c`.
- Risks: `curr_ctx` must be accurate for IRQ handler routing. Power-on failure bypasses encode but still requires lock release. There is no explicit per-call timeout here; backends rely on interrupt wait helpers.
- Study notes: unlike decoder init/deinit, this path uses encoder mutexes rather than generic hardware enable/disable wrappers.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_drv_if.h`
- Purpose: shared encoder public types and function declarations.
- Important symbols/configuration: enum values for input YUV formats, encode start modes, and set-param types; `struct venc_enc_param`, `struct venc_frame_info`, `struct venc_frm_buf`, `struct venc_done_result`; backend externs.
- Dependencies: encoder driver core types.
- Integration role: common ABI between encoder frontend, codec backends, and VPU transport.
- Risks: comments explicitly mark some enum orderings as VPU-related, so numeric stability matters.
- Study notes: `venc_frame_info` is only needed by some firmware flows, notably H.264 extended messaging.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_ipi_msg.h`
- Purpose: AP<->VPU encoder IPC wire-format definitions.
- Important symbols/configuration: encoder message IDs, init/set-param/encode/deinit request and ack structs, extended set-param/encode variants, and 34-bit encode message struct. `enum venc_ipi_msg_enc_state` reports frame/partial/skip/error completion states.
- Dependencies: fixed-width integer ABI and `enum venc_set_param_type` semantics.
- Integration role: consumed by `venc_vpu_if.c` and codec backends indirectly through VPU helpers.
- Risks: strict firmware ABI header. There are both legacy and extended paths; field packing and size must remain firmware-compatible.
- Study notes: the 34-bit path widens only frame/bitstream addresses, not the entire protocol.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_vpu_if.c`
- Purpose: encoder-side firmware transport wrapper and message marshalling.
- Important symbols/configuration: `vpu_enc_init()`, `vpu_enc_set_param()`, `vpu_enc_encode()`, `vpu_enc_deinit()`, plus internal handlers for init and encode acks. It picks legacy, extended, or 34-bit encode message layouts depending on platform flags.
- Dependencies: encoder IPC message structs, firmware send/register APIs, encoder device context list for AP-instance validation.
- Integration role: backends call these helpers to talk to firmware rather than building IPC manually.
- Risks: encode requests require 16-byte-aligned DMA addresses for all planes. `vpu_enc_send_msg()` depends on shared `failure` state being set by the interrupt handler. Unsupported set-param IDs are rejected early.
- Study notes: extended firmware mode augments config with crop-right/crop-bottom/MB count on `VENC_SET_PARAM_ENC`, which is a firmware-specific compatibility detail.

## `sources/bpf-next/drivers/media/platform/mediatek/vcodec/encoder/venc_vpu_if.h`
- Purpose: declares encoder VPU instance state and transport helper prototypes.
- Important symbols/configuration: `struct venc_vpu_inst` stores ack state, encode state, returned bitstream size/keyframe flag, mapped VSI, and IPI ID.
- Dependencies: encoder driver and generic encoder argument types.
- Integration role: embedded into codec backends such as `venc_h264_inst` and `venc_vp8_inst`.
- Risks: `state/bs_size/is_key_frm` are populated asynchronously from firmware acks; callers must only trust them after a completed IPC round trip.
- Study notes: smaller than decoder-side VPU state because encoder ABI/version handling is simpler in this subset.

## `sources/bpf-next/drivers/media/platform/mediatek/vpu/Kconfig`
- Purpose: Kconfig entry for the standalone MediaTek VPU support driver.
- Important symbols/configuration: `CONFIG_VIDEO_MEDIATEK_VPU` is tristate, depends on mem2mem/video device support and MediaTek arch or `COMPILE_TEST`.
- Dependencies: kernel Kconfig symbols.
- Integration role: enables the firmware-loading/IPI transport used by older VPU-backed codec stacks.
- Risks: none in code, but selecting this option is necessary for MT8173-style VPU transport support.
- Study notes: help text frames this as the firmware/communication layer for both decode and encode.

## `sources/bpf-next/drivers/media/platform/mediatek/vpu/Makefile`
- Purpose: Kbuild manifest for the VPU driver.
- Important symbols/configuration: builds `mtk-vpu.o` from `mtk_vpu.o` under `CONFIG_VIDEO_MEDIATEK_VPU`.
- Dependencies: Kconfig symbol above.
- Integration role: packages the low-level VPU firmware/IPC driver.
- Risks: minimal.
- Study notes: single-source module in this subset.

## `sources/bpf-next/drivers/media/platform/mediatek/vpu/mtk_vpu.c`
- Purpose: low-level MT8173-era VPU driver handling firmware load/boot, shared-memory IPI messaging, watchdog reset, extended memory allocation, IRQ processing, suspend/resume, and debugfs status.
- Important symbols/configuration: `struct mtk_vpu` owns TCM/config regs, extended DMA memory, IPI descriptors, shared send/recv buffers, clock/watchdog state, and ACK bookkeeping. Firmware names are `vpu_p.bin`/`vpu_d.bin` with newer `mediatek/mt8173/...` fallbacks. IPI transport uses `struct share_obj` in DTCM. `vpu_load_firmware()` downloads P/D images, boots the VPU, and waits for `IPI_VPU_INIT`.
- Dependencies: clock API, DMA-coherent allocation, firmware loader, DT resources, reserved memory, IRQs, and the VPU header API used by codec drivers (`vpu_ipi_register`, `vpu_ipi_send`, `vpu_mapping_dm_addr`, capability getters, watchdog registration).
- Integration role: foundational firmware transport for codec stacks using the legacy VPU rather than SCP abstraction. Decoder/encoder VPU wrappers above ultimately depend on these exported symbols on supported SoCs.
- Risks: highly hardware/ABI-sensitive. Shared-buffer size is fixed at 48 bytes, so larger messages must use alternate transports or extended protocols elsewhere. Clocking and watchdog refcounting are manual. `vpu_ipi_send()` serializes all clients via `vpu_mutex`, so long/failed transactions can block unrelated codec work. Suspend requires the VPU to reach idle within timeout.
- Study notes: DTCM vs extended memory split is important: small DM addresses map into TCM plus `VPU_DTCM_OFFSET`, larger ones into coherent extended memory. Probe decides 4GB mode based on total RAM and adjusts extended-memory programming accordingly.
