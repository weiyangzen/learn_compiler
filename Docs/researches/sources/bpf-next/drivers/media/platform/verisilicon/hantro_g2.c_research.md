# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_g2.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_g2.c`
Common G2 decoder-core interrupt/reset/address-layout helpers.

- Purpose:
  - Handles G2 IRQ/reset and computes HEVC/VP9-style decoded buffer layout offsets.
- Important symbols:
  - `hantro_g2_reset()`: “soft abort” loop for active hardware, polling until decode stops.
  - `hantro_g2_irq()`: clears interrupt/status/clock-gate bits, classifies success vs abort/warnings/error.
  - Offset helpers: `hantro_g2_chroma_offset()`, `hantro_g2_motion_vectors_offset()`, `hantro_g2_luma_compress_offset()`, `hantro_g2_chroma_compress_offset()`.
- Dependencies:
  - G2 register descriptors/macros from `hantro_g2_regs.h`.
  - HEVC compressed-size helper from `hantro_hw.h`.
- Integration role:
  - Shared support for G2 HEVC/VP9 backends and postprocessing paths.
- Risks:
  - `hantro_g2_reset()` busy-waits with `mdelay(1)` until hardware clears `DEC_E`; if abort hangs, CPU can stall hard.
  - Offset helpers assume a specific packed layout of luma, chroma, MV, and optional compression metadata inside one capture buffer.
- Study notes:
  - IRQ handler intentionally leaves hardware running after certain warning interrupts, relying on the watchdog for true hangs.
