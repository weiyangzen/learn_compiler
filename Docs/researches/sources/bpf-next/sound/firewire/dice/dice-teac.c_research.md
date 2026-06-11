# Research: sources/bpf-next/sound/firewire/dice/dice-teac.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-teac.c`
Purpose: TEAC/Tascam-specific format detection for IF-FW/DM MkII.

Important symbols/configuration: `snd_dice_detect_teac_formats()` infers whether second streams exist from `TX_NUMBER`/`RX_NUMBER` and hardcodes 16-channel low/mid layouts plus 1 MIDI port. Dependencies/integration: hooked by a special ID-table entry with nonstandard version/specifier values. Risks/study notes: no high-rate channels are exposed in visible code.
