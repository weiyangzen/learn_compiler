## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-bit.c`
Purpose: core BIT-processor runtime for non-direct CODA encode/decode paths. It drives register programming, command submission, buffer/IRAM setup, sequence init/end, interrupt completion, and bitstream-ring management for H.264/MPEG-2/MPEG-4/JPEG on different CODA products.

Important symbols/configuration:
- `coda_command_async/sync()`, `coda_wait_timeout()`, `coda_hw_reset()`: command/timeout/reset path around `CODA_REG_BIT_*` registers.
- Bitstream ring helpers: `coda_kfifo_sync_from_device()`, `coda_kfifo_sync_to_device_*()`, `coda_fill_bitstream()`, `coda_bitstream_flush()`, `coda_bit_stream_end_flag()`.
- Context/internal memory setup: `coda_alloc_context_buffers()`, `coda_alloc_framebuffers()`, `coda_setup_iram()`, `coda9_set_frame_cache()`.
- Encoder flow: `coda_start_encoding()`, `coda_prepare_encode()`, `coda_finish_encode()`.
- Decoder flow: `__coda_decoder_seq_init()`, `__coda_start_decoding()`, `coda_prepare_decode()`, `coda_finish_decode()`.
- Firmware gating: `coda_supported_firmwares[]`, `coda_check_firmware()`.

Dependencies:
- Heavy dependence on `coda.h` types/state and register macros from `coda_regs.h`.
- Uses V4L2 mem2mem/vb2 for queue ownership and metadata propagation.
- Calls helpers from `coda-h264.c`, `coda-mpeg2.c`, `coda-mpeg4.c`, `coda-gdi.c`, and optional `imx-vdoa`.
- Tracepoints via `trace.h`.

Integration role:
- Implements `coda_bit_encode_ops` and `coda_bit_decode_ops`, plugged by `coda-common.c` into per-device video nodes.
- Sits between generic mem2mem scheduling and low-level MMIO/firmware protocol.
- Maintains per-context stream metadata (`coda_buffer_meta`) so decoded/displayed frames can recover timestamps/order despite reordering and ring buffering.

Risks:
- Concurrency is delicate: `buffer_mutex`, `bitstream_mutex`, `wakeup_mutex`, `coda_mutex`, completion, and IRQ path must stay consistent.
- Many product-specific branches (`DX6`, `HX4`, `7541`, `960`) encode firmware quirks; regressions can be hardware-version specific.
- Decoder correctness relies on ring-buffer/meta synchronization; mismatches can corrupt EOS, timestamping, or reorder handling.
- Several explicit workaround paths (`CODA_960` reset after H.264, hardcoded rot index, disabled IRAM features) indicate unstable firmware/ABI behavior.

Study notes:
- Read encoder and decoder flows separately; they share helpers but diverge strongly in header handling and frame-buffer ownership.
- Follow `ctx->bit_stream_param`, `ctx->frm_dis_flg`, `ctx->display_idx`, `ctx->num_metas`, and `ctx->sequence_offset`; those fields explain most drain/reorder behavior.
- The code treats JPEG specially in both bitstream fill policy and direct hardware assumptions.

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-common.c`
Purpose: shared driver framework for CODA devices. It handles platform probe/remove, firmware loading, video-device registration, V4L2 ioctls, mem2mem scheduling, queue setup, controls, format negotiation, stream lifecycle, and context open/release.

Important symbols/configuration:
- Module params: `coda_debug`, `disable_tiling`, `disable_vdoa`, `enable_bwb`.
- Codec/device tables: `codadx6_codecs`, `codahx4_codecs`, `coda7_codecs`, `coda9_codecs`; `coda_*_video_device`; `coda_devdata[]`.
- V4L2 ioctl/m2m glue: `coda_ioctl_ops`, `coda_m2m_ops`, `coda_qops`.
- Context lifecycle: `coda_open()`, `coda_release()`, `set_default_params()`.
- Firmware/platform init: `coda_firmware_request()`, `coda_fw_callback()`, `coda_hw_init()`, `coda_probe()`, `coda_remove()`.

Dependencies:
- Kernel subsystems: platform/of, clk/reset, genalloc IRAM pool, PM runtime, debugfs, ida, workqueue.
- Media stack: V4L2 controls/events/ioctls, vb2, v4l2-mem2mem.
- Product-specific ops and IRQ handlers from `coda-bit.c` / `coda-jpeg.c`.
- Optional VDOA path through `imx-vdoa.h`.

Integration role:
- Central orchestrator: converts platform-specific device type data into registered mem2mem video nodes and per-open `coda_ctx`.
- Selects direct JPEG vs BIT ops, chooses supported formats, and wires generic streaming/job execution to codec-specific `coda_context_ops`.
- Manages firmware image upload/reordering and reinitialization across PM resume.

Risks:
- Format negotiation is stateful and queue-dependent; wrong ordering by userspace can leave capture format stale.
- EOS/STOP semantics are spread across buffer flags, meta lists, wakeups, and `V4L2_EVENT_EOS`; easy area for deadlocks or last-buffer bugs.
- `coda_approximate_timeperframe()` and compressed `framerate` encoding are nontrivial and may be sensitive to edge inputs.
- Probe/runtime resume assume firmware buffer and MMIO/register programming survive/require reinit depending on PM domain state.

Study notes:
- Start with `coda_open()` -> `set_default_params()` -> queue init -> controls.
- Then trace `VIDIOC_S_FMT`, `REQBUFS`, `STREAMON`, `device_run/job_ready`, and `STREAMOFF` to see how codec-specific ops are invoked.
- The `coda_video_device` tables are the key abstraction for exposing different nodes/capabilities per hardware generation.

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-gdi.c`
Purpose: programs CODA960 GDI address-mapping registers for linear vs macroblock-raster tiled frame layouts.

Important symbols/configuration:
- Mapping macros: `XY2_*`, `RBC_*`.
- Tables: `xy2ca_zero_map`, `xy2ca_tiled_map`, `rbc2axi_tiled_map`.
- Entry point: `coda_set_gdi_regs()`.

Dependencies:
- Uses `coda.h` for `struct coda_ctx`, device access, and tiled-map enum values.
- Writes CODA9 GDI registers via `coda_write()` and `CODA9_*` macros.

Integration role:
- Called before encode/decode/JPEG runs when CODA960 needs GDI configured to match `ctx->tiled_map_type`.
- Bridges higher-level format/tile decisions from `coda-common.c` and `coda-bit.c`/`coda-jpeg.c` into actual hardware address transform tables.

Risks:
- Purely table-driven hardware programming: small table mistakes can yield silent image corruption rather than clear failures.
- Only two modes are supported here; unsupported/changed hardware mappings would require new tables, not minor logic tweaks.

Study notes:
- The comments explain the meaning of CA/RA/BA address fields better than the code flow.
- Read this alongside `ctx->tiled_map_type` handling in `coda-common.c` and frame-cache setup in `coda-bit.c`.

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-h264.c`
Purpose: H.264 helper logic for parsing SPS profile/level, generating filler NAL padding, mapping profile/level IDs to V4L2 enums, and patching SPS cropping in encoder output.

Important symbols/configuration:
- `coda_sps_parse_profile()`: extracts `profile_idc`/`level_idc` from an SPS NAL in an input buffer.
- `coda_h264_filler_nal()`, `coda_h264_padding()`: creates alignment filler NALs.
- `coda_h264_profile()`, `coda_h264_level()`: codec-ID to V4L2 control mapping.
- `struct rbsp` plus `rbsp_read_*`/`rbsp_write_*`: minimal RBSP bitstream parser/writer.
- `coda_h264_sps_fixup()`: rewrites SPS cropping fields for non-CODA960 encoders.

Dependencies:
- `coda.h`, vb2 buffer access, Linux bit helpers like `fls`, dimension rounding macros.
- Used from both common/control code and BIT encode/decode paths.

Integration role:
- Decoder side: helps infer reorder capability and expose parsed profile/level controls early.
- Encoder side: compensates for firmware inability to emit correct frame-crop metadata on some products, and provides header-alignment padding.

Risks:
- SPS fixup supports only a restricted subset of profiles and explicitly rejects VUI handling; streams needing those paths fail.
- Bit-level RBSP rewriting is fragile: size bounds, stop-bit placement, and field ordering must remain exact.
- `coda_find_nal_header()` assumes start-code-delimited byte stream, not length-prefixed Annex B alternatives.

Study notes:
- The SPS fixup path matters only for H.264 encode on non-960 products with non-16-aligned visible dimensions.
- The helper is intentionally narrow; it is not a general H.264 parser.

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-jpeg.c`
Purpose: JPEG-specific support for both classic CODA table programming and CODA960 direct JPEG encode/decode pipelines, including header parsing/generation, Huffman/Q-matrix handling, BBC/GBU setup, and JPEG IRQ completion.

Important symbols/configuration:
- JPEG marker constants and CODA9 format enum (`CODA9_JPEG_FORMAT_*`).
- Default Huffman and quantization tables: `luma_dc/chroma_dc/luma_ac/chroma_ac`, `luma_q/chroma_q`.
- Shared helpers: `coda_jpeg_write_tables()`, `coda_jpeg_check_buffer()`, `coda_jpeg_decode_header()`, `coda_set_jpeg_compression_quality()`.
- CODA960 encode ops: `coda9_jpeg_start_encoding()`, `coda9_jpeg_prepare_encode()`, `coda9_jpeg_finish_encode()`.
- CODA960 decode ops: `coda9_jpeg_start_decoding()`, `coda9_jpeg_prepare_decode()`, `coda9_jpeg_finish_decode()`.
- IRQ: `coda9_jpeg_irq_handler()`.

Dependencies:
- V4L2 JPEG parser API (`v4l2_jpeg_parse_header`) and scan/header structs.
- `coda.h` state, GDI helpers, DMA-contig buffers, mem2mem queueing, tracepoints.
- Uses `coda_hw_reset()` after each direct JPEG run as a workaround.

Integration role:
- Supplies both generic JPEG table support for BIT mode and full direct JPEG `coda9_jpeg_*_ops` for CODA960 nodes selected in `coda-common.c`.
- Converts parsed JPEG headers into hardware-specific Huffman/Q-matrix/BBC/GBU register programming.

Risks:
- Huffman table generation/validation is complex and split across encode/decode representations; malformed tables can fail late or subtly.
- Direct JPEG paths rely on many magic register sequences and post-run reset workarounds, indicating hardware sensitivity.
- Decode header path currently requires 3 components and limited subsampling support; unsupported JPEG variants fail.
- Some buffers are reused as static/default tables (`luma_q`, `chroma_q`) and later conditionally freed/reset; ownership assumptions matter.

Study notes:
- Separate “generic JPEG helpers” from “CODA960 direct JPEG pipeline”; they serve different node types.
- Header generation is done in software for direct encode, while entropy-coded payload is produced by hardware after the synthesized header.

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-mpeg2.c`
Purpose: MPEG-2 utility helpers for mapping parsed profile/level IDs to V4L2 enums and detecting a sequence+extension header prefix in an input buffer.

Important symbols/configuration:
- `coda_mpeg2_profile()`, `coda_mpeg2_level()`.
- `coda_mpeg2_parse_headers()`: recognizes 22-byte or 86-byte header layouts, with optional following start-code prefix.

Dependencies:
- `coda.h`, V4L2 MPEG-2 enum definitions, basic `memcmp`.

Integration role:
- Used by control/profile reporting and by BIT decoder bitstream prefill logic when the first buffer is too small and headers may need to be repeated for sequence init.

Risks:
- Header detection is heuristic and only checks specific leading layouts; valid but differently arranged MPEG-2 headers will not be recognized.
- No full parsing of quant matrices/extensions beyond fixed offsets.

Study notes:
- This is a narrow “can we safely duplicate the leading headers?” helper, not a general MPEG-2 parser.

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-mpeg4.c`
Purpose: MPEG-4 utility helpers for profile/level mapping and detection of initial visual object headers suitable for header repetition/padding logic.

Important symbols/configuration:
- `coda_mpeg4_profile()`, `coda_mpeg4_level()`.
- `coda_mpeg4_parse_headers()`: validates `VOS` + `VO` prefix and returns one of three small header lengths.

Dependencies:
- `coda.h`, V4L2 MPEG-4 enums, `memcmp`.

Integration role:
- Supports parsed profile/level reporting and initial-bitstream header duplication in BIT decode startup, similar to the MPEG-2 helper.

Risks:
- Detection only matches a small set of exact header layouts; streams with extra/variant headers will return 0 and skip the workaround.
- No deep MPEG-4 syntax parsing.

Study notes:
- Like `coda-mpeg2.c`, this file exists mainly to make first-buffer padding safer during decoder sequence initialization.

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda.h`
Purpose: shared internal ABI for the CODA driver family. It defines core structs, per-context/per-device state, operation tables, helper prototypes, debug macro, and key constants used across all compilation units.

Important symbols/configuration:
- Core objects: `struct coda_dev`, `struct coda_ctx`, `struct coda_devtype`, `struct coda_codec`, `struct coda_context_ops`.
- Runtime state: `struct coda_params`, `struct coda_buffer_meta`, `struct coda_q_data`, `struct coda_iram_info`, `struct coda_internal_frame`.
- Constants: `CODA_MAX_FRAMEBUFFERS`, `FMO_SLICE_SAVE_BUF_SIZE`, `V4L2_CID_CODA_MB_ERR_CNT`, product IDs, tiled-map enums.
- Inline helpers: `get_q_data()`, `coda_get_bitstream_payload()`, `coda_bitstream_can_fetch_past()`, `coda_jpeg_scale()`.
- External ops/hooks: encode/decode ops, IRQ handlers, helper prototypes for H.264/MPEG/JPEG.

Dependencies:
- Pulls in V4L2, vb2, debugfs, kfifo, mutex, ratelimit, and register definitions from `coda_regs.h`.
- Also references VDOA types.

Integration role:
- Central contract tying together common framework, BIT engine, direct JPEG engine, and codec helpers.
- Encodes much of the driver’s state machine in `coda_ctx` fields shared across workqueue, IRQ, mem2mem, and control paths.

Risks:
- `struct coda_ctx` is large and highly stateful; field interactions (`initialized`, `hold`, `bit_stream_param`, `display_idx`, `frm_dis_flg`, sequences, mutexes) are easy to misuse.
- The header exposes many product-/firmware-specific assumptions directly to all units, so changes ripple widely.

Study notes:
- Read `struct coda_ctx` carefully before diving into any `.c` file; most complex behaviors are just transformations of this state.
- The function-pointer split in `struct coda_context_ops` is the architectural seam between generic V4L2 glue and codec-path implementations.
