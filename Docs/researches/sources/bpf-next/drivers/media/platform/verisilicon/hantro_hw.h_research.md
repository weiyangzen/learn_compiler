# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_hw.h

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_hw.h`
Shared hardware/codec interface header for backend-specific code.

- Purpose:
  - Defines codec-private context structs, aux-buffer abstractions, format/size helpers, and exported function prototypes across the Hantro backend set.
- Important symbols:
  - `struct hantro_aux_buf`: common coherent/DMA buffer wrapper.
  - Codec-private contexts:
    - `hantro_h264_dec_hw_ctx`
    - `hantro_hevc_dec_hw_ctx`
    - `hantro_mpeg2_dec_hw_ctx`
    - `hantro_vp8_dec_hw_ctx`
    - `hantro_vp9_dec_hw_ctx`
    - `hantro_av1_dec_hw_ctx`
    - `hantro_postproc_ctx`
  - `struct hantro_codec_ops` and `struct hantro_postproc_ops`: backend plug-in interfaces used by `ctx->codec_ops` and `variant->postproc_ops`.
  - Size/layout helpers for macroblocks, MV areas, HEVC compression metadata, VP9/AV1 superblocks.
- Dependencies:
  - V4L2 control structs for H.264/HEVC/VP9/AV1.
  - Rockchip AV1 probability/film-grain headers.
- Integration role:
  - Primary internal ABI between platform glue, backend implementations, and variant tables.
- Risks:
  - `hantro_h264_mv_size()` uses `MB_WIDTH(height)` rather than `MB_HEIGHT(height)`, which looks suspicious for non-square frames and likely affects buffer sizing in postproc paths.
  - Many prototypes refer to files not present in this subset; only visible consumers should be assumed.
- Study notes:
  - `MAX_POSTPROC_BUFFERS`, `NUM_REF_PICTURES`, and buffer-size helpers shape capture-buffer ABI and aux-buffer allocation pressure across codecs.
