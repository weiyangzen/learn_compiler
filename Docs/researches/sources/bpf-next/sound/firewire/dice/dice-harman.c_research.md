# Research: sources/bpf-next/sound/firewire/dice/dice-harman.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-harman.c`
Purpose: hardcoded format detection for Harman/Lexicon I-ONYX FW810S.

Important symbols/configuration: `snd_dice_detect_harman_formats()` fills the same stream shape for low/mid rates. Dependencies/integration: another probe-time fallback instead of dynamic detection. Study note: no high-rate support is advertised here.
