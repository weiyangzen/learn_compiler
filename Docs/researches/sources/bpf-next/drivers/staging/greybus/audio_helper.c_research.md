# Research: sources/bpf-next/drivers/staging/greybus/audio_helper.c

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/greybus/audio_helper.c`
- Purpose: ALSA SoC helper routines for DAPM widget linking/removal and control cleanup.
- Important symbols: `gbaudio_dapm_link_component_dai_widgets()`, `gbaudio_dapm_free_controls()`, `gbaudio_remove_component_controls()`.
- Dependencies/integration: used by codec module registration/unregistration to attach dynamically parsed topology pieces to the live card.
- Risks: `gbaudio_dapm_link_dai_widget()` only logs intended links; the actual `snd_soc_dapm_add_path()` call is commented out, so “linking” is currently non-operative here. The free helpers manually manipulate DAPM/path internals, which is fragile against ALSA core changes.
- Study notes: removal logic searches widgets by name within the card’s widget list, so prefixed naming from topology parsing is part of its contract.
