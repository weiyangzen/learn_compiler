# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_midi.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_midi.c`
- Purpose: tracks ALSA sequencer MIDI ports as legacy OSS MIDI devices and converts between ALSA events and raw MIDI bytes.
- Important symbols: per-port `struct seq_oss_midi`; global table `midi_devs[]`; discovery helpers `snd_seq_oss_midi_lookup_ports`, `snd_seq_oss_midi_check_new_port`, `snd_seq_oss_midi_check_exit_port`; open/close/reset/input/output helpers.
- Dependencies/integration: uses ALSA sequencer port subscription APIs, `snd_midi_event` coder/decoder, OSS read queue, and timer timestamping.
- Risks: `snd_seq_oss_midi_clear_all()` frees devices without `snd_use_lock_sync()`, unlike targeted removal, so teardown depends on higher-level quiescence. `snd_seq_oss_midi_reset()` intentionally does not close devices, leaving subscriptions live. Shared global tables are protected by a spinlock plus per-device `open_mutex`.
- Study notes: readable ports require `PERM_READ`, writable ports require `PERM_WRITE`; incoming ALSA events are converted to either OSS channel events or byte streams depending on `seq_mode`.
