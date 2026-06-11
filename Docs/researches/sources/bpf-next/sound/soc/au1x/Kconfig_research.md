# Research: sources/bpf-next/sound/soc/au1x/Kconfig

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/au1x/Kconfig`
- Purpose: Kconfig menu for Alchemy/Au1x ASoC support, split between older Au1000-class audio blocks and newer PSC-based blocks, plus board machine drivers.
- Important symbols/config: `SND_SOC_AU1XPSC`, `SND_SOC_AU1XAUDIO`, controller sub-options (`_I2S`, `_AC97`, `_AC97C`, `_I2SC`), and board configs `SND_SOC_DB1000` / `SND_SOC_DB1200`.
- Dependencies/integration: ties audio support to `MIPS_ALCHEMY`; AC97 options select `AC97_BUS`, `SND_AC97_CODEC`, and `SND_SOC_AC97_BUS`; board configs pull in controller and codec dependencies.
- Risks: board options combine multiple functional blocks under one symbol, so enabling a board driver also drags in controller/codec stacks that may not be needed independently.
- Study notes: the file documents the split between PSC+DBDMA designs and older DMA+AC97C/I2SC designs, which explains the parallel driver sets in this directory.
