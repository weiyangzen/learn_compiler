# Research: sources/bpf-next/sound/soc/kirkwood/kirkwood.h

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/kirkwood/kirkwood.h`
Purpose: shared register definitions, constants, and private-state struct for the Kirkwood audio stack.

Important symbols/configuration: play/record control registers, DCO/clock control, interrupt bits, I2S format/size masks, buffer limits, and `struct kirkwood_dma_data`.

Dependencies/integration: included by both `kirkwood-dma.c` and `kirkwood-i2s.c`.

Risks/study notes: many values encode hardware-specific semantics that the C files depend on directly; e.g. enable masks combine I2S and SPDIF bits, and `KIRKWOOD_AUDIO_BUF_MAX` drives DMA constraints.
