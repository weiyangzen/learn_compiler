# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_g1_mpeg2_dec.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_g1_mpeg2_dec.c`
G1 MPEG-2 stateless decoder backend.

- Purpose:
  - Maps MPEG-2 sequence/picture/quantization controls onto raw G1 registers and frame/reference buffer addresses.
- Important symbols:
  - Local `G1_REG_*` definitions shadow a subset of decoder register layout directly in this file instead of relying only on `hantro_g1_regs.h`.
  - `hantro_g1_mpeg2_dec_set_quantisation()`: copies quant matrices into an auxiliary DMA table and programs its base.
  - `hantro_g1_mpeg2_dec_set_buffers()`: selects forward/backward/current field/frame buffers based on picture type/structure.
  - `hantro_g1_mpeg2_dec_run()`: applies request controls, writes decoder mode/config registers, buffer setup, then starts decode.
- Dependencies:
  - `hantro_mpeg2_dec_copy_qtable()` and DMA aux buffer from `hantro_mpeg2.c`.
  - V4L2 MPEG-2 stateless controls.
- Integration role:
  - Provides the MPEG-2-specific `codec_ops->run()` implementation for G1 variants.
- Risks:
  - Reference selection for field pictures is branch-heavy and ABI-sensitive; wrong top/bottom-field pairing will decode but with subtle corruption.
  - Uses destination format dimensions (`ctx->dst_fmt`) for macroblock geometry and offsets, so format-reset correctness matters.
- Study notes:
  - This backend manually builds most register fields in-file rather than through `struct hantro_reg` descriptors, unlike newer G2 code.
