# Research: sources/bpf-next/sound/synth/emux/emux_seq.c

Source group: `group-004402-36212453e28e`
Grouped report: `Docs/researches/groups/group-004402-36212453e28e_research.md`

## `sources/bpf-next/sound/synth/emux/emux_seq.c`
- Purpose/integration: kernel sequencer client/port management for EMUX, including channel-set creation, event routing, usage counting, reset behavior, and optional virtual rawmidi attachment.
- Important symbols/deps: `snd_emux_init_seq()` creates the kernel client and ports; `snd_emux_create_port()` allocates `struct snd_emux_port` plus MIDI channels; `snd_emux_event_input()` forwards to `snd_midi_process_event()` with `emux_ops`; `snd_emux_{inc,dec}_count()` manage module/card references and global “used” state.
- Risks/study notes: `snd_emux_use()` ignores the return value of `__snd_emux_inc_count()`, so failure to pin modules would not propagate to the caller; port creation/reset flow is important context for all higher MIDI behavior, especially `port_mode`, `drum_flags`, and `ctrls[]`.
