# Research: sources/bpf-next/sound/synth/emux/emux_hwdep.c

Source group: `group-004402-36212453e28e`
Grouped report: `Docs/researches/groups/group-004402-36212453e28e_research.md`

## `sources/bpf-next/sound/synth/emux/emux_hwdep.c`
- Purpose/integration: exposes EMUX-specific hwdep ioctls for soundfont patch loading, sample reset/removal, memory-available queries, and misc mode control.
- Important symbols/deps: `snd_emux_hwdep_ioctl()` dispatches `SNDRV_EMUX_IOCTL_*`; `snd_emux_hwdep_load_patch()` handles both GUS patches and EMUX soundfont operations; `snd_emux_init_hwdep()` creates the hwdep device and binds `emu` as private data.
- Risks/study notes: `snd_emux_init_hwdep()` calls `snd_card_register(emu->card)` itself, which is unusual because card registration is often expected at the outer driver layer after all devices are attached; `snd_emux_hwdep_misc_mode()` is one of the few places using `array_index_nospec()` for hardened user-controlled indexing.
