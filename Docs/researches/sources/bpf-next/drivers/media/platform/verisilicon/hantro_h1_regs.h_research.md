# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_h1_regs.h

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_h1_regs.h`
Register/bitfield map for the H1 encoder block.

- Purpose:
  - Defines H1 encoder register offsets and packing macros for JPEG/H.264/VP8 encoder modes.
- Important symbols/configuration:
  - Core control/interrupt: `H1_REG_INTERRUPT`, `H1_REG_AXI_CTRL`, `H1_REG_ENC_CTRL`, `H1_REG_IN_IMG_CTRL`.
  - JPEG-specific ranges: `H1_REG_JPEG_LUMA_QUAT(i)`, `H1_REG_JPEG_CHROMA_QUAT(i)`.
  - Also includes many H.264/VP8 encoder-related registers even though only JPEG backend is in this subset.
- Dependencies:
  - Used by encoder backends via `vepu_*` accessors.
- Integration role:
  - Hardware ABI layer for H1-family encode support.
- Risks/study notes:
  - Macros are purely write-side packing helpers; no descriptor abstraction exists here, so backend code must manually compose entire words correctly.
  - Some names reflect multiple codec modes on shared registers, similar to G1/G2 register aliasing.
