# Research: sources/bpf-next/drivers/media/platform/chips-media/coda/coda-bit.c

Source group: `group-002183-f4a711fc2304`
Grouped report: `Docs/researches/groups/group-002183-f4a711fc2304_research.md`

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
