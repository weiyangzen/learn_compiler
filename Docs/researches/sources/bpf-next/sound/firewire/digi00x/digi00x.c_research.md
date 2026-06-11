# Research: sources/bpf-next/sound/firewire/digi00x/digi00x.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/digi00x/digi00x.c`
- Purpose: Top-level module/driver glue for Digi 002/003 card lifecycle.
- Important symbols/configuration: Matches Digidesign vendor `0x00a07e`, console/rack model IDs, and spec version `0x000001`. `name_card()` derives ALSA card strings from FireWire CSR model text and GUID.
- Dependencies/integration: Probe sequence is `snd_card_new()` -> init locks/state -> `snd_dg00x_stream_init_duplex()` -> proc/PCM/MIDI/hwdep creation -> async transaction registration -> `snd_card_register()`. Update re-registers async address and refreshes stream resources under mutex.
- Risks: `snd_dg00x_update()` ignores errors from `snd_dg00x_transaction_reregister()`. Removal depends on `snd_card_free()` blocking until ALSA character devices are gone.
- Study notes: Console-vs-rack distinction is stored as `is_console`, presumably for other files such as MIDI/hwdep behavior.
