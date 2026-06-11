# Research: sources/bpf-next/sound/firewire/fireface/ff.c

Source group: `group-004216-85f3bfa0969a`
Grouped report: `Docs/researches/groups/group-004216-85f3bfa0969a_research.md`

## `sources/bpf-next/sound/firewire/fireface/ff.c`
- Purpose: Fireface module entry point, probe/remove/update, and static model/spec table.
- Important symbols/configuration: `spec_ff800`, `spec_ff400`, `spec_ucx`, and `spec_ufx_802` define PCM channel counts, MIDI port counts, protocol implementation, and async MIDI addressing. Device table matches all models with vendor/specifier `OUI_RME`.
- Dependencies/integration: Probe order is transaction registration first, then naming, stream init, proc, MIDI, PCM, hwdep, optional message parser allocation, and card registration.
- Risks: `snd_ff_update()` does not take the mutex before `snd_ff_stream_update_duplex()`, unlike Digi; it is a simpler abort-only path, but concurrent user operations must rely on lower-layer synchronization.
- Study notes: `model_id` is identical across entries; differentiation comes from `version` and `driver_data`.
