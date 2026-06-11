# Research: sources/bpf-next/sound/soc/amd/acp/acp-sof-mach.c

Source group: `group-004263-73ece151ad65`
Grouped report: `Docs/researches/groups/group-004263-73ece151ad65_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-sof-mach.c`
- Purpose: board-ID based SOF machine driver for non-SoundWire ACP platforms.
- Important symbols: static `acp_card_drvdata` presets (`sof_rt5682_rt1019_data`, `sof_nau8821_max98388_data`, etc.); `acp_sof_probe()` allocates an `snd_soc_card`, applies DMI TDM quirk, sets `acp_rev`, invokes `acp_sofdsp_dai_links_create()`, then registers the card; `board_ids[]` maps platform IDs to those topology presets.
- Dependencies/integration: all topology construction is delegated to `acp-mach-common.c`.
- Risks: the preset `acp_card_drvdata` objects are file-static and directly mutated in probe (`tdm_mode`, `acp_rev`), so multiple cards would share state; `card->drvdata` points at static storage rather than per-device copies.
- Study notes: this file is mostly a topology catalog; to understand actual routing and codec behavior, follow the chosen preset into `acp_sofdsp_dai_links_create()`.
