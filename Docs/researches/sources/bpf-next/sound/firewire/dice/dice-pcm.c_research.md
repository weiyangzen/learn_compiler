# Research: sources/bpf-next/sound/firewire/dice/dice-pcm.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/dice/dice-pcm.c`
Purpose: ALSA PCM frontend for DICE devices.

Important symbols/configuration: rate/channel constraints by DICE rate mode, `pcm_open/hw_params/hw_free/prepare/trigger/pointer/ack`, and `snd_dice_create_pcm()`. Dependencies/integration: reads clock source/rate via transaction layer, uses `snd_dice_stream_get_rate_mode()`, AMDTP AM824 constraints, and duplex stream manager. Risks/study notes: high-rate “double PCM frame” quirk alters period/buffer math and is easy to mishandle; stream device index maps directly to DICE stream index.
