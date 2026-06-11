# Research: sources/bpf-next/sound/soc/au1x/psc-ac97.c

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/au1x/psc-ac97.c`
- Purpose: PSC-based AC97 CPU DAI driver for Au12x0/Au1550, plus AC97 bus ops for codec register access and reset.
- Important symbols: singleton `au1xpsc_ac97_workdata`; `au1xpsc_ac97_read/write()` poll `PSC_AC97EVNT_CD`; `au1xpsc_ac97_hw_params()` enforces one shared sample width/rate across active streams and re-enables the controller around config changes.
- Dependencies/integration: uses PSC register macros from `psc.h` and SoC register definitions from `<asm/mach-au1x00/au1xxx_psc.h>`; DAI startup supplies DMA IDs to the PSC PCM component.
- Risks: only one controller instance is supported because AC97 bus ops are global and context lookup is singleton-based; stop path busy-waits on `PSC_AC97STAT_TB/RB`; rate and sample width mismatches are rejected once either direction is already active.
- Study notes: probe preserves the PSC clock-source selection, switches the PSC into AC97 mode, names the DAI after the device instance, and installs global AC97 ops before component registration.
