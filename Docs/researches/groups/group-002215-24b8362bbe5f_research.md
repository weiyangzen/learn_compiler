## `sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-hw.c`
- Purpose: low-level BDISP blitter programming layer. It owns hardware reset/IRQ ack, DMA-backed node/filter allocation, scale-factor computation, and node construction for each blit request.
- Important symbols: `MAX_SRC_WIDTH` and `MAX_VERTICAL_STRIDES` drive source splitting; `struct bdisp_op_cfg` captures derived operation state; `bdisp_h_spec[]`/`bdisp_v_spec[]` are baked filter coefficient tables indexed by 6.10 fixed-point scale increments; `bdisp_hw_update()` is the execution entry point.
- Dependencies: relies on `bdisp.h` context/device structures, `bdisp-reg.h` register/bit definitions, and conversion matrices/filter metadata from `bdisp-filter.h`. Uses kernel DMA API, V4L2 pixel formats, and MMIO helpers (`readl`/`writel`).
- Integration role: `bdisp-v4l2.c` prepares buffers and calls `bdisp_hw_reset()` then `bdisp_hw_update()`. This file turns V4L2 frame/crop/flip state into one or more hardware nodes linked through `nip`, then starts AQ1 processing.
- Risks: filter DMA storage is global static state, so allocation/free is device-global rather than per-context; scale arithmetic truncates with integer math and rejects extreme ratios; interlaced handling is “top field only” and halves vertical increment in place; wide-frame splitting assumes at most two vertical strides.
- Study notes: `bdisp_hw_build_node()` is the core routine worth tracing first. It simultaneously handles RGB/YUV conversion, planar/semi-planar routing, 4:2:0 chroma resampling, crop offsets, and flip-adjusted destination coordinates.

## `sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-reg.h`
- Purpose: ABI-style hardware description for BDISP nodes and register map.
- Important symbols: `struct bdisp_node` matches the hardware node layout written into DMA memory; register offsets like `BLT_AQ1_IP`, `BLT_AQ1_LNA`, `BLT_CTL`, `BLT_ITS`; bitfields such as `BLT_INS_*`, `BLT_TTY_*`, `BLT_FCTL_*`; color-format encodings `BDISP_RGB565`, `BDISP_NV12`, `BDISP_YUV_3B`.
- Dependencies: used directly by `bdisp-hw.c`; expects Linux `u32`/`BIT()` definitions.
- Integration role: this header is the contract between software node builder and the BDISP hardware command queue.
- Risks: structure packing/layout must stay exact; comments show sparse “groups” and some fields are intentionally unused, so accidental reordering would silently break hardware.
- Study notes: understanding `BLT_INS_*` source-selection bits and `BLT_TTY_*` target/source format bits is necessary to read node construction logic.

## `sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp-v4l2.c`
- Purpose: V4L2 mem2mem frontend for the BDISP blitter.
- Important symbols: `bdisp_formats[]` supported input/output formats, `bdisp_device_run()` job launcher, VB2 ops (`bdisp_qops`), format/crop ioctls, runtime PM hooks, and IRQ handlers (`bdisp_irq_handler`/`bdisp_irq_thread`).
- Dependencies: uses V4L2 M2M, VB2 DMA-contig, runtime PM, platform IRQ/clock APIs, and the hardware helpers from `bdisp-hw.c`.
- Integration role: owns user-facing `/dev/video*` behavior. It translates queue state and controls into `bdisp_ctx` fields, maps vb2 buffers to DMA addresses, starts hardware, and completes jobs on interrupt/timeout.
- Risks: stop/suspend/error paths are state-heavy (`BDISP_CTX_STOP_REQ`, `ST_M2M_RUNNING`, `ST_M2M_SUSPENDING`) and easy to race; `bdisp_get_addr()` derives plane addresses from contiguous layout assumptions instead of per-plane vb2 addresses; selection alignment uses `w_align` for height alignment in one path.
- Study notes: the execution path is `streamon` → `device_run` → `bdisp_get_bufs` → `bdisp_hw_reset`/`bdisp_hw_update` → IRQ thread → `bdisp_job_finish`. Review that before ioctl details.

## `sources/bpf-next/drivers/media/platform/st/sti/bdisp/bdisp.h`
- Purpose: shared internal types for the BDISP driver.
- Important symbols: `MAX_NB_NODE`, `struct bdisp_fmt`, `struct bdisp_frame`, `struct bdisp_ctx`, `struct bdisp_dev`, and debug snapshot types `bdisp_request`/`bdisp_dbg`.
- Dependencies: includes V4L2/VB2 types, clock/platform headers, and expects `struct bdisp_node` from `bdisp-reg.h` to be visible to consumers.
- Integration role: central schema connecting V4L2 state, hardware node memory, device-level synchronization, and debug/perf bookkeeping across `bdisp-v4l2.c` and `bdisp-hw.c`.
- Risks: node count is compile-time limited to `2 * 2`; `paddr[4]` allows more planes than currently used, but queue code only supports single-contig allocation.
- Study notes: `bdisp_ctx` is lightweight and per-filehandle; hardware-global data such as clock, regs, IRQ queue, and debugfs live in `bdisp_dev`.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/Kconfig`
- Purpose: Kconfig entry points for the DELTA decoder driver and its MJPEG subfeature.
- Important symbols: `VIDEO_STI_DELTA`, `VIDEO_STI_DELTA_MJPEG`, hidden aggregator `VIDEO_STI_DELTA_DRIVER`.
- Dependencies: requires `V4L_MEM2MEM_DRIVERS`, `VIDEO_DEV`, STI arch or `COMPILE_TEST`; selects `VIDEOBUF2_DMA_CONTIG`, `V4L2_MEM2MEM_DEV`, and `RPMSG`.
- Integration role: build-time gating for the decoder core and the only visible codec backend in this subset.
- Risks: actual module build depends on at least one codec option; `VIDEO_STI_DELTA_DRIVER` is implicitly driven by MJPEG support, so adding codecs would need Kconfig extension.
- Study notes: this file explains why `st-delta` only exists when MJPEG is enabled in the current code snapshot.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/Makefile`
- Purpose: object composition for the `st-delta` module.
- Important symbols: `st-delta-y := delta-v4l2.o delta-mem.o delta-ipc.o delta-debug.o`; conditional MJPEG objects `delta-mjpeg-hdr.o` and `delta-mjpeg-dec.o`.
- Dependencies: tied to `CONFIG_VIDEO_STI_DELTA_DRIVER` and `CONFIG_VIDEO_STI_DELTA_MJPEG`.
- Integration role: shows the core/codec split clearly: generic V4L2 + memory + IPC + debug, then codec-specific parser/decoder pieces.
- Risks: no other codec objects are linked here, so format enumeration is limited to what `delta-v4l2.c` compiles in.
- Study notes: useful map for reading order; `delta-v4l2.c` is orchestrator, MJPEG pieces plug in through `struct delta_dec`.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-cfg.h`
- Purpose: global DELTA decoder configuration constants.
- Important symbols: firmware version string `DELTA_FW_VERSION`, min/max dimensions, 32x32 frame alignment, default stream/frame formats, `DELTA_MAX_FRAMES`, autosuspend delay, and decoder registry cap `DELTA_MAX_DECODERS`.
- Dependencies: uses V4L2 fourccs and `VIDEO_MAX_FRAME`; conditionally declares `mjpegdec`.
- Integration role: shared policy layer consumed by `delta.h`, `delta-v4l2.c`, and codec code.
- Risks: `DELTA_MAX_FRAMES` derives from heuristics and then clamps to `VIDEO_MAX_FRAME`; changing one constant affects queue sizing and decoder buffer pressure.
- Study notes: alignment and frame-count macros directly shape vb2 negotiation and buffer lifecycle behavior.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-debug.c`
- Purpose: human-readable formatting and summary tracing for decoder state.
- Important symbols: `delta_streaminfo_str()`, `delta_frameinfo_str()`, `delta_trace_summary()`.
- Dependencies: `delta.h` for stream/frame/context structures and flags.
- Integration role: used by `delta-v4l2.c` on instance release and for debug logging around format negotiation.
- Risks: string formatting assumes caller-provided buffers; `%4.4s` on fourcc fields is standard but endian-sensitive in logs.
- Study notes: these helpers are read-only and safe entry points to understand which fields matter operationally.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-debug.h`
- Purpose: declarations for DELTA debug-formatting helpers.
- Important symbols: prototypes for the three functions from `delta-debug.c`.
- Dependencies: requires forward visibility of `struct delta_streaminfo`, `struct delta_frameinfo`, and `struct delta_ctx`.
- Integration role: lightweight bridge so other files can log consistent stream/frame summaries.
- Risks: none beyond usual forward-declaration coupling.
- Study notes: minimal header; behavior is entirely in the `.c` file.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-ipc.c`
- Purpose: synchronous host-to-firmware IPC transport over RPMsg for decoder instance open/configure/decode/close.
- Important symbols: `enum delta_ipc_fw_command`, packed message structs, `delta_ipc_open/set_stream/decode/close`, RPMsg callback `delta_ipc_cb()`, `IPC_SANITY_TAG`.
- Dependencies: RPMsg framework, DELTA core types, and DMA buffer helpers from `delta-mem.h`.
- Integration role: codec backends use this as their firmware RPC layer. It allocates shared DMA memory, passes physical addresses to firmware, waits on `completion`, and records firmware-side instance handles.
- Risks: synchronous waiting with fixed `IPC_TIMEOUT` can stall paths; callback trusts `host_hdl` returned from firmware after only a tag check; pointer-range validation uses arithmetic on `void *`; shared `completion`/`cb_err` state is reused per context.
- Study notes: the design avoids command-payload copies after `open()` by forcing later params/status buffers to live inside a preallocated shared IPC buffer.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-ipc.h`
- Purpose: public interface and protocol usage contract for DELTA firmware IPC.
- Important symbols: APIs `delta_ipc_init/exit/open/set_stream/decode/close` plus detailed comments describing parameter residency requirements.
- Dependencies: depends on DELTA context/buffer/param types.
- Integration role: codec implementations, notably MJPEG, include this header to talk to firmware without knowing RPMsg details.
- Risks: contract is strict about param/status memory being inside the shared IPC buffer; misuse will fail validation in `delta-ipc.c`.
- Study notes: comments here are more informative than the implementation for understanding intended buffer ownership.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mem.c`
- Purpose: thin DMA allocation/free wrapper for DELTA hardware-visible buffers.
- Important symbols: `hw_alloc()` and `hw_free()`, storing `size/paddr/vaddr/name/attrs` in `struct delta_buf`.
- Dependencies: uses `delta.h` for context/error counters and Linux DMA API.
- Integration role: shared by IPC and likely other decoder-side allocations outside this subset.
- Risks: no NULL-guard in `hw_free()`; uses `DMA_ATTR_WRITE_COMBINE`, which is appropriate for shared DMA but worth tracking if firmware expects cache-coherent semantics.
- Study notes: error accounting increments `ctx->sys_errors`, which later feeds debug summaries.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mem.h`
- Purpose: declarations for DELTA DMA helpers.
- Important symbols: prototypes for `hw_alloc()` and `hw_free()`.
- Dependencies: expects `struct delta_ctx` and `struct delta_buf`.
- Integration role: included by IPC and codec code that need hardware-visible memory.
- Risks: none in the header itself.
- Study notes: very small abstraction layer; buffer metadata actually lives in `delta.h`.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mjpeg-dec.c`
- Purpose: MJPEG decoder backend implementing `struct delta_dec` via firmware IPC.
- Important symbols: private `struct delta_mjpeg_ctx`, `delta_mjpeg_ipc_open()`, `delta_mjpeg_ipc_decode()`, `delta_mjpeg_decode()`, error classification helpers, exported decoder descriptor `mjpegdec`.
- Dependencies: DELTA core API, IPC layer, header parser (`delta-mjpeg.h`), and firmware ABI structs (`delta-mjpeg-fw.h`).
- Integration role: this is the only concrete decoder registered in `delta-v4l2.c`. It parses JPEG headers locally, negotiates stream/frame info, allocates output frames from the generic core, and submits decode commands to firmware.
- Risks: first access unit is consumed primarily for header discovery; resolution limit is only area-based (`DELTA_MAX_RESO`), not independent width/height caps; output assumes NV12 is available only through the firmware’s “decimated” path with `JPEG_ADDITIONAL_FLAG_420MB`.
- Study notes: `decode()` has two phases: before `ctx->header` exists, it only parses headers; after that, it opens firmware lazily and starts real decode. That split explains why stream startup in `delta-v4l2.c` decodes a header AU first.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mjpeg-fw.h`
- Purpose: firmware-facing ABI definition for MJPEG decode commands and return values.
- Important symbols: `jpeg_video_decode_init_params_t`, `jpeg_decode_params_t`, `jpeg_decode_return_params_t`, buffer-address structs, enums for enable flags, decimation factors, additional flags, and detailed firmware error codes.
- Dependencies: pure type/enum header; consumed by codec and IPC paths.
- Integration role: hard contract between Linux driver and remote decoder firmware. Field sizes are all 32-bit oriented to keep message layout stable.
- Risks: any layout mismatch breaks firmware communication; one enum value appears suspiciously malformed (`JPEG_VDEC_ADVANCED_2_INT = 0x000000208`), which is likely intentional legacy ABI but worth verifying against firmware sources.
- Study notes: the driver uses only a small subset here: init params, decode params, return status, error enum, and `JPEG_ADDITIONAL_FLAG_420MB`.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mjpeg-hdr.c`
- Purpose: local MJPEG header scanner/parser for SOI/SOF-based stream introspection.
- Important symbols: `delta_mjpeg_read_header()`, helper `delta_mjpeg_read_sof()`, marker constants `MJPEG_SOI`, `MJPEG_SOF_0`, `MJPEG_SOF_1`.
- Dependencies: DELTA core for logging/context and `delta-mjpeg.h` for header structs.
- Integration role: provides the early stream probe used before firmware decode startup, allowing V4L2 stream/frame info negotiation.
- Risks: parser is intentionally shallow; it only extracts SOF dimensions/component count and does not validate the full JPEG syntax; raw pointer casts to `__be16 *` assume unaligned access is acceptable on target architectures.
- Study notes: `data_offset` records the SOI position so firmware decode can skip leading junk/prefix bytes in the AU.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mjpeg.h`
- Purpose: MJPEG-specific shared structures and parser declaration.
- Important symbols: `struct mjpeg_component`, `struct mjpeg_header`, `MJPEG_MAX_COMPONENTS`, `delta_mjpeg_read_header()`.
- Dependencies: includes `delta.h`.
- Integration role: used by both header parser and MJPEG backend to cache parsed stream metadata.
- Risks: component entries are defined but not actually filled by the parser in this subset; only header count/size fields are consumed.
- Study notes: minimal codec-local state container, not a complete JPEG syntax model.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-v4l2.c`
- Purpose: main DELTA V4L2 mem2mem decoder driver and instance scheduler.
- Important symbols: decoder registry `delta_decoders[]`, format negotiation helpers, EOS handling (`delta_decoder_stop_cmd()` / `delta_complete_eos()`), workqueue decode path `delta_run_work()`, vb2 ops for AUs and output frames, device probe/remove/PM.
- Dependencies: V4L2 M2M, VB2 DMA-contig, runtime PM, clocks, DELTA core types, IPC init/exit, and codec backends via `struct delta_dec`.
- Integration role: central orchestrator for stream setup, decoder selection, AU/frame queueing, timestamp FIFO management, frame recycling, and module registration as `/dev/video*`.
- Risks: startup sequence depends on the first OUTPUT buffer containing enough stream header data; timestamps are assigned FIFO-style and can drift if codec discards/holds frames in unexpected ways; EOS completion may be delayed until a free capture buffer reappears.
- Study notes: the state machine is small but important: `WF_FORMAT` → `WF_STREAMINFO` → `READY` → `WF_EOS`/`EOS`. Most subtle behavior follows from that progression.

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta.h`
- Purpose: shared internal contract for the DELTA decoder framework.
- Important symbols: instance states `enum delta_state`, data carriers `delta_streaminfo`, `delta_frameinfo`, `delta_au`, `delta_frame`, pluggable decoder interface `struct delta_dec`, device/context structs `delta_dev` and `delta_ctx`, and frame-state flags.
- Dependencies: V4L2 M2M, RPMsg, and config constants from `delta-cfg.h`.
- Integration role: defines the generic decode framework that codec backends plug into. `delta-v4l2.c` uses the callbacks; codec code fills them.
- Risks: buffer lifecycle is state-flag driven rather than refcounted, so misuse of `DELTA_FRAME_*` transitions can wedge reuse; `instance_id` is `u8`, so debug names wrap.
- Study notes: `struct delta_dec` is the key abstraction. Reading its callback comments gives the intended handshake better than any single implementation file.

## `sources/bpf-next/drivers/media/platform/st/sti/hva/Kconfig`
- Purpose: Kconfig for the HVA encoder driver and optional debugfs support.
- Important symbols: `VIDEO_STI_HVA`, `VIDEO_STI_HVA_DEBUGFS`.
- Dependencies: V4L mem2mem, `VIDEO_DEV`, STI arch or `COMPILE_TEST`; selects VB2 DMA-contig and V4L2 M2M.
- Integration role: build-time enablement for the encoder module and its debug instrumentation.
- Risks: debugfs option exposes internal state and register dumps; suitable for diagnostics, not production by default.
- Study notes: unlike DELTA, HVA is a single visible config symbol plus optional debugfs.

## `sources/bpf-next/drivers/media/platform/st/sti/hva/Makefile`
- Purpose: object list for `st-hva`.
- Important symbols: base objects `hva-v4l2.o hva-hw.o hva-mem.o hva-h264.o`; conditional `hva-debugfs.o`.
- Dependencies: `CONFIG_VIDEO_STI_HVA` and `CONFIG_VIDEO_STI_HVA_DEBUGFS`.
- Integration role: shows clean separation between V4L2 frontend, hardware executor, DMA helpers, codec backend, and optional diagnostics.
- Risks: only H.264 backend is present in this subset.
- Study notes: reading order is likely `hva-hw.*` and `hva-h264.c` first if the goal is hardware/task understanding.

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-debugfs.c`
- Purpose: debugfs reporting for HVA device, contexts, and performance metrics.
- Important symbols: `format_ctx()`, perf helpers `hva_dbg_perf_begin/end/compute`, debugfs show callbacks (`device_show`, `encoders_show`, `last_show`, `regs_show`, `ctx_show`), and create/remove helpers.
- Dependencies: debugfs/seq_file, V4L2 control menu helpers, `hva.h`, `hva-hw.h`.
- Integration role: exposes runtime introspection for encoder instances and device registers, and snapshots the last closed context into `hva->dbg.last_ctx`.
- Risks: `memcpy(&hva->dbg.last_ctx, ctx, sizeof(*ctx))` copies live pointers/embedded structs by value for diagnostics only; reported averages depend on correct begin/end pairing.
- Study notes: useful for understanding which control knobs the encoder cares about: bitrate mode, GOP, aspect, entropy, CPB size, QP bounds, PAR, and SEI frame packing.

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-h264.c`
- Purpose: H.264 encoder backend that builds hardware task descriptors and manages codec-private buffers.
- Important symbols: large task ABI structs `hva_h264_td`/`hva_h264_po`, profile table `h264_infos_list[]`, `hva_h264_prepare_task()`, NAL helpers for slice header/SEI/filler data, and exported encoders `nv12h264enc` / `nv21h264enc`.
- Dependencies: `hva.h`, `hva-hw.h`, V4L2 H.264 control enums, and HVA DMA allocators.
- Integration role: converts V4L2 controls plus input/output buffers into a hardware command buffer, executes it through `hva_hw_execute_task()`, then post-processes the produced stream size and optional filler NAL.
- Risks: ABI here is hardware-specific and densely packed; many constants are magic firmware/hardware values; SPS/PPS presence is assumed in keyframe output buffers prepared elsewhere; framerate correction for numerators `>= 536` silently rescales bitrate.
- Study notes: `hva_h264_prepare_task()` is the central function. It mixes policy (bitrate/level clipping), memory layout, ESRAM placement, and NAL bookkeeping in one place.

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-hw.c`
- Purpose: HVA hardware management: probe, PM, IRQ handling, register setup, and task execution.
- Important symbols: HVA register offsets, IRQ top/thread handlers for status and error channels, `hva_hw_probe()`, `hva_hw_execute_task()`, runtime PM hooks, and optional register dump.
- Dependencies: platform resources, clocks, runtime PM, IRQ framework, `hva.h`/`hva-hw.h`.
- Integration role: owns direct interaction with the encoder IP. Codec backends prepare a DMA task buffer; this file pushes the command FIFO, waits for completion, and maps interrupt status back to a `hva_ctx`.
- Risks: single `completion` and `protect_mutex` serialize the entire device, so one stuck task blocks all instances; context lookup relies on 8-bit client IDs embedded in hardware status; PM/error paths manipulate interrupts and clocks in tight sequence.
- Study notes: task submission writes two FIFO words: command+client ID, then task descriptor physical address. That is the essential software/hardware boundary.

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-hw.h`
- Purpose: public hardware-layer declarations for HVA.
- Important symbols: version IDs, `enum hva_hw_cmd_type`, and prototypes for probe/remove/runtime/task-execute helpers.
- Dependencies: includes `hva-mem.h` for `struct hva_buffer`.
- Integration role: lets V4L2/core code invoke hardware execution without exposing register-level details.
- Risks: command enum values are part of hardware ABI; accidental renumbering would break submission.
- Study notes: only `H264_ENC` is used in this subset; the other commands imply broader client-management capability in the IP.

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-mem.c`
- Purpose: DMA buffer allocator/free helper for HVA encoder resources.
- Important symbols: `hva_mem_alloc()` and `hva_mem_free()`, backed by `struct hva_buffer`.
- Dependencies: `hva.h`, `hva-mem.h`, DMA API, devm allocation.
- Integration role: used by `hva-h264.c` to allocate sequence info, reference/reconstructed frames, and task descriptors.
- Risks: buffer wrappers are devm-allocated but DMA memory itself is manually freed, so call pairing matters; no NULL checks in free.
- Study notes: unlike DELTA’s helper, this one allocates a separate metadata object per buffer and returns it via double pointer.

## `sources/bpf-next/drivers/media/platform/st/sti/hva/hva-mem.h`
- Purpose: HVA DMA-buffer type and allocator declarations.
- Important symbols: `struct hva_buffer`, `hva_mem_alloc()`, `hva_mem_free()`.
- Dependencies: expects `struct hva_ctx` visibility from includers.
- Integration role: small shared API between HVA core/hardware and codec backend code.
- Risks: none in the header itself.
- Study notes: `struct hva_buffer` is the task/resource handle passed all the way down to `hva_hw_execute_task()`.
