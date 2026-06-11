# Research: sources/bpf-next/sound/firewire/dice/dice-mytek.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-mytek.c`
Purpose: hardcoded format table for Mytek Stereo 192 DSD-DAC.

Important symbols/configuration: `struct dice_mytek_spec`, single `stereo_192_dsd_dac` table, and `snd_dice_detect_mytek_formats()`. Dependencies/integration: probe-time fallback with no MIDI support. Study note: comments explicitly say other Mytek DICE models are not covered.
