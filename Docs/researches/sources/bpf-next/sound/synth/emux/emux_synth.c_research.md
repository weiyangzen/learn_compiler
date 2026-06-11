# Research: sources/bpf-next/sound/synth/emux/emux_synth.c

Source group: `group-004402-36212453e28e`
Grouped report: `Docs/researches/groups/group-004402-36212453e28e_research.md`

## `sources/bpf-next/sound/synth/emux/emux_synth.c`
- Purpose/integration: main MIDI synth engine for EMUX, implementing note on/off, controller updates, port/channel modulation, zone lookup, voice setup, voice termination, and timer-delayed releases.
- Important symbols/deps: core entry points are `snd_emux_note_on/off`, `snd_emux_control`, `snd_emux_update_{channel,port}`, `snd_emux_terminate_all`, and `snd_emux_init_voices`; helper logic centers on `setup_voice()`, `calc_{volume,pan,pitch}()`, `get_bank()`, and `get_zone()`; depends on soundfont search and backend `emu->ops` callbacks like `get_voice`, `prepare`, `trigger`, `release`, `terminate`, and `update`.
- Risks/study notes: many backend ops are invoked while `voice_lock` is held, so hardware implementations must be atomic/non-sleeping; the timer-based pending-release path exists specifically to avoid same-jiffy note-on/note-off glitches, making `snd_emux_timer_callback()` part of normal correctness, not just cleanup.
