# Research: sources/bpf-next/sound/core/seq/oss/seq_oss_event.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/seq/oss/seq_oss_event.c`
- Purpose: converts OSS legacy event records into ALSA sequencer events and handles echo/input callbacks back from ALSA.
- Important symbols: dispatcher `snd_seq_oss_process_event()`, converters `extended_event`, `chn_voice_event`, `chn_common_event`, `timing_event`, note/control builders, and callback `snd_seq_oss_event_input()`.
- Dependencies/integration: uses synth, MIDI, timer, readq, and writeq helpers plus legacy `union evrec` layouts. Echo events are used for sync wakeups and readback behavior.
- Risks: several conversions depend on legacy semantics and magic values (`note == 255`, `note >= 128`, pitch conversions). Comment notes `TMR_ECHO` byte packing is little-endian specific.
- Study notes: in “music mode” many legacy/synth-only event forms are rejected; note-on/off behavior varies by `event_passing` policy in synth descriptors.
