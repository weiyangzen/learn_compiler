# Research: sources/bpf-next/include/sound/seq_midi_emul.h

Source group: `group-003852-6ac551f6f549`
Grouped report: `Docs/researches/groups/group-003852-6ac551f6f549_research.md`

## `sources/bpf-next/include/sound/seq_midi_emul.h`
- Purpose: MIDI channel-state emulation helpers for sequencer clients that do not natively understand MIDI state.
- Important symbols/config: `struct snd_midi_channel` tracks per-channel program, pitchbend, controls, notes, GM RPNs, and mode flags; `struct snd_midi_channel_set` groups channels per port; `struct snd_midi_op` is the driver callback vtable; many macros alias `control[]` indexes and compose coarse/fine pairs such as `SNDRV_GM_VOLUME()`.
- Dependencies/integration/risk: depends on `seq_kernel.h` and is fed by sequencer events via `snd_midi_process_event()`. Risks are statefulness and legacy protocol quirks: GS/XG/GM mode handling, NRPN/RPN interpretation, and note/control arrays all require callers to preserve channel-set lifetime correctly.
