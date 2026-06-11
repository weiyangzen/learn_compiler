# Research: sources/bpf-next/drivers/dma/ioat/registers.h

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/ioat/registers.h`
- Purpose: MMIO and PCI register map plus bit definitions for I/OAT controller/channel programming.
- Important symbols/configuration: global offsets like `IOAT_DMA_CAP_OFFSET`, `IOAT_INTRCTRL_OFFSET`; channel registers like `IOAT_CHANCTRL_OFFSET`, `IOAT_CHANSTS_OFFSET`, `IOAT_CHANERR_OFFSET`; capability bits `IOAT_CAP_*`; error bits/masks `IOAT_CHANERR_*`.
- Dependencies/integration/risk/study notes: used everywhere in the I/OAT driver for raw register access and hardware feature gating; integration role is purely ABI/configuration; study notes are to correlate these constants with `dma.c` recovery paths and `init.c` capability pruning.
