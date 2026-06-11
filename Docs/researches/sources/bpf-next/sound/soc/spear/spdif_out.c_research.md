# Research: sources/bpf-next/sound/soc/spear/spdif_out.c

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/spear/spdif_out.c`
- Purpose: playback-only SPDIF output DAI with mute kcontrol, dynamic clock-divider programming, and suspend/resume restore logic.
- Important symbols/config: `spdif_out_clock()` derives the divider from `core_freq` and sample rate; `.hw_params()` chooses one of several core clock families; `spdif_mute()` maps ALSA mute state to `SPDIF_OPMODE_*`; PM resume reconfigures hardware when `running` is true.
- Dependencies/integration/risks: depends on platform data DMA filter settings, a clock, MMIO, and the common SPEAr PCM registration helper. Visible risk: `pdata` is dereferenced in probe without a null check, unlike `spdif_in.c`.
