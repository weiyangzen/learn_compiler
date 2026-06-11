# Research: sources/bpf-next/drivers/media/platform/chips-media/coda/coda.h

Source group: `group-002183-f4a711fc2304`
Grouped report: `Docs/researches/groups/group-002183-f4a711fc2304_research.md`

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
