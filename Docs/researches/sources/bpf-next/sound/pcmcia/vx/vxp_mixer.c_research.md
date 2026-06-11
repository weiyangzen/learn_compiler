# Research: sources/bpf-next/sound/pcmcia/vx/vxp_mixer.c

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/pcmcia/vx/vxp_mixer.c`
- Purpose: exposes mic-related ALSA controls for VXpocket-family cards, with different behavior for VXPOCKET vs VXP440.
- Important symbols: `vx_mic_level_*` implement 0..8 gain control with TLV dB scale; `vx_mic_boost_*` implement boolean boost for VXP440; `vxp_add_mic_controls()` selects the appropriate control by `_chip->type`.
- Dependencies: ALSA control/TLV APIs, `struct vx_core`, `struct snd_vxpocket`, and low-level setters `vx_set_mic_level()` / `vx_set_mic_boost()`.
- Integration role: plugged into `snd_vxpocket_ops.add_controls`, so VX core calls this while building the control set.
- Risks: `chip->mic_level` is reused as either a level or a boolean boost state depending on card type; code is consistent but easy to misuse elsewhere.
- Study notes: locking is via `_chip->mixer_mutex`, not the lower-level hardware lock used in `vxp_ops.c`, so control state and hardware writes are serialized at the mixer layer.
