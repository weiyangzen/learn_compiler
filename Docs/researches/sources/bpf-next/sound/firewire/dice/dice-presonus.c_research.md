# Research: sources/bpf-next/sound/firewire/dice/dice-presonus.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-presonus.c`
Purpose: hardcoded format detection for Presonus FireStudio.

Important symbols/configuration: `dice_presonus_spec`, CSR model scan, and `snd_dice_detect_presonus_formats()`. Dependencies/integration: chosen via ID table; sets MIDI presence on first stream only. Study note: exact match support is limited to one visible model ID.
