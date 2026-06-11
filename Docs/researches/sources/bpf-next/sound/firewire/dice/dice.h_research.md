# Research: sources/bpf-next/sound/firewire/dice/dice.h

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice.h`
Purpose: shared DICE driver state and API definitions.

Important symbols/configuration: `struct snd_dice`, `MAX_STREAMS`, `enum snd_dice_rate_mode`, transaction wrapper inlines, and declarations for stream/PCM/MIDI/HWDEP/model-detect helpers. Dependencies/integration: consolidates ALSA, FireWire, AM824, iso resources, notifications, and stream caches into one driver object. Study note: `snd_dice` carries both control-plane state and all stream/resource arrays, so most DICE files mutate shared fields here.
