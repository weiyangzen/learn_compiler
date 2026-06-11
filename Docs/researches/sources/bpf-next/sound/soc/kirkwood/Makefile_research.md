# Research: sources/bpf-next/sound/soc/kirkwood/Makefile

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/kirkwood/Makefile`
Purpose: Kbuild rules for the Kirkwood audio controller and Armada 370 DB machine driver.

Important symbols/configuration: `snd-soc-kirkwood-y := kirkwood-dma.o kirkwood-i2s.o`; `snd-soc-armada-370-db-y := armada-370-db.o`.

Dependencies/integration: `snd-soc-kirkwood.o` combines the DMA component and CPU DAI logic into one module.

Risks/study notes: unlike some newer drivers, the PCM component and CPU DAI are tightly coupled into a single SoC module.
