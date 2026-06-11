# Research: sources/bpf-next/sound/soc/amd/acp/acp-legacy-mach.c

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-legacy-mach.c`
Purpose: generic legacy ACP machine-driver wrapper that instantiates card topology from `acp_card_drvdata` templates and ACPI/DMI data.

- Important symbols: several static `acp_card_drvdata` presets (`rt5682_rt1019_data`, `rt5682s_max_data`, `es83xx_rn_data`, etc.), optional codec-specific ops init in `acp_asoc_init_ops()`, suspend/resume wrappers, main probe `acp_asoc_probe()`, and `board_ids[]` mapping platform names to those templates.
- Dependencies: `acp-mach.h`, `acp3x-es83xx` helpers, ASoC ACPI machine data, DMI quirk table `acp_quirk_table`, and helper functions `acp_ops_*` / `acp_legacy_dai_links_create()` not shown here.
- Integration role: allocates a `snd_soc_card`, attaches the selected template, applies codec-specific ops, configures widgets/routes through helper callbacks, derives ACP revision from platform data, applies TDM DMI quirks, builds DAI links, then registers the card.
- Risks: much of the real behavior is delegated to helpers not visible here, so this file mainly wires policy; `driver_data` stores pointers cast through `kernel_ulong_t`, so lifetime relies on static storage; TDM quirk handling is boolean-ish and easy to miss.
- Study notes: this is the machine-layer counterpart to `acp-legacy-common.c`; one selects the card template, the other provides hardware/common ACP behavior.
