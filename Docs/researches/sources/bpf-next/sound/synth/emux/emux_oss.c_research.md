# Research: sources/bpf-next/sound/synth/emux/emux_oss.c

Source group: `group-004402-36212453e28e`
Grouped report: `Docs/researches/groups/group-004402-36212453e28e_research.md`

## `sources/bpf-next/sound/synth/emux/emux_oss.c`
- Purpose/integration: optional OSS sequencer emulation wrapper that creates EMUX-backed OSS synth ports, translates OSS private events into EMUX operations, and supports OSS patch loading/ioctl semantics.
- Important symbols/deps: `oss_callback` wires open/close/ioctl/load_patch/reset; `snd_emux_open_seq_oss()` creates a dedicated port via `snd_emux_create_port()`; `emuspec_control()` and `gusspec_control()` translate AWE/GUS-specific OSS commands into EMUX events/effects.
- Risks/study notes: raw event parsing uses casts like `*(unsigned short *)&event[4]` and `*(int *)&event[4]`, which are endian/alignment sensitive; this code path is gated by `CONFIG_SND_SEQUENCER_OSS` and is largely compatibility plumbing, not the primary MIDI path.
