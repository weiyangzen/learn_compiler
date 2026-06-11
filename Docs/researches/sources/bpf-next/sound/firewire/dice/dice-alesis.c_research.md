# Research: sources/bpf-next/sound/firewire/dice/dice-alesis.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-alesis.c`
Purpose: hardcoded stream-format detection for Alesis iO14/iO26 and MasterControl.

Important symbols/configuration: static PCM channel tables and `snd_dice_detect_alesis_formats()`/`snd_dice_detect_alesis_mastercontrol_formats()`. Dependencies/integration: populates `snd_dice` channel/midi caches during probe instead of querying extension/current-format paths. Risks/study notes: logic infers iO14 vs iO26 from `TX_NUMBER_AUDIO`; wrong firmware values would mis-size all ALSA exposure.
