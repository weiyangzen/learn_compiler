# Research: sources/bpf-next/sound/soc/amd/vangogh/Makefile

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/vangogh/Makefile`
- Purpose: Kbuild manifest for VanGogh ACP5x legacy audio support.
- Important symbols/config: builds PCI parent, I2S CPU DAI, PCM DMA, and machine driver; machine is gated by `CONFIG_SND_SOC_AMD_VANGOGH_MACH`.
- Dependencies/integration: shows the same parent/DMA/DAI/machine layering used elsewhere.
- Risks/study notes: useful for scoping which objects participate in the non-SOF VanGogh path.
