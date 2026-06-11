# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_hevc.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_hevc.c`
Generic HEVC decode preparation, reference-buffer bookkeeping, and tile/scaling auxiliary-memory allocation.

- Purpose:
  - Validates SPS/output-format constraints, allocates/reallocates HEVC aux buffers, manages internal reference-buffer slots, and chooses whether reference compression is used.
- Important symbols/configuration:
  - Module param `hevc_use_compression` gates RFC/compressed-reference usage.
  - `hantro_hevc_ref_init()`, `hantro_hevc_get_ref_buf()`, `hantro_hevc_add_ref_buf()`: internal ref-buffer POC-to-DMA tracking.
  - `tile_buffer_reallocate()`: sizes border-processing buffers from PPS tile column count, picture height, and bit depth.
  - `hantro_hevc_validate_sps()`: enforces tile-format dimension alignment when `V4L2_PIX_FMT_NV12_4L4` is selected.
  - `hantro_hevc_dec_prepare_run()`: fetches controls, validates SPS, ensures tile buffers exist.
  - `hantro_hevc_dec_init()/exit()`: allocate/free tile-size and scaling-list buffers and initialize compression policy.
- Dependencies:
  - HEVC stateless controls.
  - Compression/postproc helpers from `hantro_hw.h` and `hantro_postproc.c`.
- Integration role:
  - Shared preparation layer for G2 HEVC decode backend.
- Risks:
  - `tile_buffer_reallocate()` frees/reallocates only when tile-column count grows; shrinking tile layouts keep larger old buffers, which is fine but worth knowing.
  - Failure cleanup is partial but careful; follow the exact error labels if modifying allocations.
  - Compression enablement is tied to `hantro_needs_postproc(ctx, ctx->vpu_dst_fmt)`, so postproc policy affects buffer ABI.
- Study notes:
  - Bit-depth-dependent tile buffer sizing makes control ordering important: `ctx->bit_depth` must already reflect SPS-driven format state.
