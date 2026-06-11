# Research: sources/bpf-next/sound/soc/spear/spdif_in_regs.h

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/spear/spdif_in_regs.h`
- Purpose: register offsets and bit definitions for the SPEAr SPDIF input block.
- Important symbols/config: defines control, IRQ, and status register layout including `SPDIF_XTRACT_16BIT`, `SPDIF_FIFO_THRES_16`, and IRQ bits.
- Dependencies/integration/risks: pure hardware-definition header; correctness is critical because the driver programs raw bits directly.
