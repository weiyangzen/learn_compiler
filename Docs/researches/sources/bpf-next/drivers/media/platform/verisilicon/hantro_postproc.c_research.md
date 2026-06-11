# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_postproc.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_postproc.c`
Common post-processing support for G1 pipeline mode and G2 raster/downscale output, plus decoder-side intermediate-buffer management.

- Purpose:
  - Decides whether postproc is needed, configures PP registers per generation, and allocates intermediate decoded-frame buffers when the final capture format differs from the hardware decode format.
- Important symbols:
  - `hantro_needs_postproc()`: central policy hook combining `ctx->need_postproc` and format metadata.
  - G1 PP descriptors in `hantro_g1_postproc_regs`.
  - Generation-specific enable/disable routines:
    - `hantro_postproc_g1_enable()/disable()`
    - `hantro_postproc_g2_enable()/disable()`
  - Buffer management:
    - `hantro_postproc_buffer_size()`
    - `hantro_postproc_alloc()`
    - `hantro_postproc_init()`
    - `hantro_postproc_get_dec_buf_addr()`
    - `hantro_postproc_free()`
  - `hanto_postproc_enum_framesizes()`: generation-specific frame-size enumeration hook.
- Dependencies:
  - G1/G2 register maps, format-depth helper(s) from `hantro_v4l2.h`, and codec-specific MV/compression sizing helpers from `hantro_hw.h`.
- Integration role:
  - Bridges codec backends and final user-visible capture format when hardware needs an intermediate decode surface or scaling/raster-scan conversion.
- Risks:
  - Intermediate-buffer sizing depends on codec FourCC and helper formulas; any size bug becomes memory corruption under decode load.
  - The same typoed public symbol `hanto_postproc_enum_framesizes()` appears here too.
  - G1 enable path only supports `V4L2_PIX_FMT_YUYV` output in the visible switch; unsupported formats warn and still write `dst_pp_fmt = 0`.
- Study notes:
  - For HEVC, postproc buffer sizing optionally includes compression metadata if `ctx->hevc_dec.use_compression` is set, so PP allocation and codec policy are coupled.
