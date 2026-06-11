# Research: sources/bpf-next/sound/firewire/dice/dice-focusrite.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-focusrite.c`
Purpose: special format detection for a Focusrite Saffire Pro 40 variant lacking TCAT extension support.

Important symbols/configuration: `snd_dice_detect_focusrite_pro40_tcd3070_formats()` hardcodes low/mid-rate channel counts. Dependencies/integration: selected directly from `dice_id_table` for one model quirk. Study note: this is a narrow escape hatch for a nonstandard hardware revision.
