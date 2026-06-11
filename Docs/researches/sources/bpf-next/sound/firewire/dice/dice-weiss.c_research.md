# Research: sources/bpf-next/sound/firewire/dice/dice-weiss.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-weiss.c`
Purpose: hardcoded format detection for several Weiss DICE devices.

Important symbols/configuration: multiple `dice_weiss_spec` tables and `snd_dice_detect_weiss_formats()` with CSR model lookup. Dependencies/integration: probe-time cache fill only; no MIDI paths are enabled. Study note: most models are simple 2-channel layouts, with AFI1 as the notable 24/16/8-channel exception.
