# Research: sources/bpf-next/sound/soc/amd/vangogh/acp5x-mach.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/vangogh/acp5x-mach.c`
- Purpose: board/machine driver for VanGogh handheld designs, selecting one of two codec topologies: `NAU8821 + CS35L41` or `NAU8821 + MAX98388`.
- Important symbols/config: DMI-based card selection via `acp5x_vg_quirk_table`, headphone jack setup `acp5x_8821_init()`, rate/channel/sample-bits constraints, codec-specific hw_params ops, DAPM widgets/routes, codec conf prefixes for left/right speakers.
- Dependencies/integration: binds `"acp5x_i2s_playcap.*"` CPU DAIs and `"acp5x_i2s_dma.0"` platform to external codecs `nau8821`, `cs35l41`, `max98388`. Uses `acp5x_platform_info` to route headset vs speaker traffic onto SP vs HS ACP interfaces.
- Risks/study notes: only DMI-matched Valve boards probe. The file encodes board policy more than hardware control; tracing startup ops is the main way to see how stream routing is chosen.
