# Research: sources/bpf-next/sound/firewire/dice/dice.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice.c`
Purpose: module entry/probe/remove/bus-reset logic for DICE devices, plus the model ID table.

Important symbols/configuration: `check_dice_category()`, `check_clock_caps()`, `dice_card_strings()`, `dice_probe()`, `dice_bus_reset()`, and `dice_id_table`. Dependencies/integration: ties together transaction init, model-specific format detection, duplex stream init, proc/PCM/MIDI/HWDEP creation, and FireWire driver registration. Risks/study notes: probe behavior depends heavily on whether `driver_data` supplies a detector; bus reset re-registers notifications then forces stream-side resynchronization rather than transparent recovery.
