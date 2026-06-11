# Research: sources/bpf-next/drivers/pcmcia/cirrus.h

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/cirrus.h`
Purpose: register/mask definitions for Cirrus Logic PD67xx/PD68xx PCMCIA/CardBus bridges. Important symbols: ExCA register offsets (`PD67_MISC_CTL_1`, `PD67_FIFO_CTL`, `PD67_EXT_INDEX`, `PD67_TIME_*`, etc.), extension-register indices, and bit definitions for power, DMA, IRQ routing, and window/timing configuration. Dependencies: pure macro header; consumed by bridge drivers such as `pd6729`/`yenta`-style code elsewhere. Integration role: ABI-level hardware description for programming Cirrus bridge registers. Risks/study notes: mixed support for multiple chip generations is encoded in shared names, so callers must know which registers/bits are valid on which device.
