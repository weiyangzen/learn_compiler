# Research: sources/bpf-next/sound/soc/bcm/bcm63xx-i2s.h

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/bcm/bcm63xx-i2s.h`
- Purpose: shared register and private-structure header for BCM63xx I2S + PCM support.
- Important symbols: register offsets/bit masks for TX/RX blocks, IRQ thresholds, descriptor FIFOs, slave/master mode bits, and `I2S_MISC_CFG`; `struct bcm_i2s_priv` carries device, regmap, clock, active substreams, and DMA descriptor pointers.
- Dependencies/integration: declares the external PCM helper entry points `bcm63xx_soc_platform_probe/remove`; also references `struct i2s_dma_desc`, which must come from another file outside this prompt.
- Risks: the header is tightly coupled to an unseen PCM implementation and DMA descriptor definition, so it is not independently meaningful without the rest of the BCM63xx stack.
- Study notes: TX/RX descriptor FIFO depth constants and threshold masks explain the controller-side IRQ setup done in `bcm63xx-i2s-whistler.c`.
