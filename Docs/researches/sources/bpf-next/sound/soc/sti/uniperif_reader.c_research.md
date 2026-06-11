# Research: sources/bpf-next/sound/soc/sti/uniperif_reader.c

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/sti/uniperif_reader.c`
- Purpose: capture-side implementation for STI uniperipheral reader blocks, covering PCM/TDM formatting, IRQ error handling, DAI ops, and init.
- Dependencies/integration: paired with `sti_uniperif.c` and `uniperif.h`; registers IRQs, exposes TDM constraint helpers during startup, and uses generic DMAengine PCM for data movement.
- Risks/study notes: the same trigger-limit precedence bug appears here (`!trigger_limit % 2`); `prepare()` enables DMA and some recovery-related interrupt masks, but the visible IRQ handler only reacts to FIFO errors; as with the player path, a single stored `substream` pointer is the anchor for stop/error handling.
