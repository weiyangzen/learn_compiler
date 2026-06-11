# Research: sources/bpf-next/sound/core/seq/seq_midi_emul.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/seq/seq_midi_emul.c`
- Purpose: driver-independent MIDI state tracker/emulator for GM/GS/XG semantics over sequencer events.
- Important symbols: `snd_midi_process_event()`, `do_control()`, `note_off()`, `rpn()`, `nrpn()`, `sysex()`, `snd_midi_channel_set_clear()`, `snd_midi_channel_alloc_set()/free_set()`.
- Dependencies: sequencer events, `sound/seq_midi_emul.h` channel/op structures, MIDI controller constants from `asoundef.h`, and `snd_seq_expand_var_event()` for SysEx extraction.
- Integration role: lets hardware/software drivers keep channel/controller/program state and receive normalized callbacks (`note_on`, `note_off`, `control`, `nrpn`, `sysex`, etc.) without reimplementing common MIDI semantics.
- Risks/study notes: SysEx handling uses a fixed 64-byte stack buffer and ignores longer variable events if expansion does not fit; many event types intentionally fall through as unimplemented; RPN updates internal state but does not call a dedicated callback here.
