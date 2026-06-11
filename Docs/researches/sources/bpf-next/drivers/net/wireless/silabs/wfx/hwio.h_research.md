# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/hwio.h

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/hwio.h`
- Purpose: public API and bit definitions for hardware register access.
- Important symbols: prototypes for direct/indirect read-write functions, `CFG_*` config register bits, `CTRL_*` control register bits, and `IGPR_*` fields.
- Integration/risk/study notes: highly relevant study file because the rest of the driver uses these symbolic bits everywhere. The DMA warning on buffers is important and easy to miss.
