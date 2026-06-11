# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_g1.c

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_g1.c`
Minimal G1 decoder-core interrupt/reset support.

- Purpose:
  - Handles G1 decode completion IRQ and a basic software reset sequence.
- Important symbols:
  - `hantro_g1_irq()`: reads `G1_REG_INTERRUPT`, treats `DEC_RDY_INT` as success and everything else as error, clears interrupt, re-enables clock gating, then calls `hantro_irq_done()`.
  - `hantro_g1_reset()`: disables IRQ generation, re-enables clock gate, issues `G1_REG_SOFT_RESET`.
- Dependencies:
  - G1 register definitions from `hantro_g1_regs.h`.
  - Global job completion path in `hantro_drv.c`.
- Integration role:
  - Shared by all G1-family decode backends (H.264, MPEG-2, VP8).
- Risks/study notes:
  - IRQ classification is intentionally coarse: any non-`DEC_RDY_INT` interrupt becomes `VB2_BUF_STATE_ERROR`.
  - Reset is very short and assumes software-reset semantics are sufficient for stuck hardware.
