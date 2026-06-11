# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_mpeg2.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_mpeg2.c`
Generic MPEG-2 aux-buffer handling and quant-matrix reordering.

- Purpose:
  - Reorders userspace MPEG-2 quantization matrices into hardware layout and manages the DMA qtable buffer.
- Important symbols:
  - `zigzag[]`: reorder map.
  - `hantro_mpeg2_dec_copy_qtable()`: copies four quant matrices into one 256-byte table in hardware order.
  - `hantro_mpeg2_dec_init()/exit()`: allocate/free coherent qtable buffer.
- Dependencies:
  - V4L2 MPEG-2 quantization control.
  - Context storage in `ctx->mpeg2_dec`.
- Integration role:
  - Shared setup code consumed by the G1 MPEG-2 backend.
- Risks/study notes:
  - `hantro_mpeg2_dec_copy_qtable()` silently returns if either pointer is null; callers do not get explicit failure feedback.
