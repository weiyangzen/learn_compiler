# Research: sources/bpf-next/sound/isa/gus/gus_mixer.c

Source group: `group-004229-28b07844d9ee`
Grouped report: `Docs/researches/groups/group-004229-28b07844d9ee_research.md`

## `sources/bpf-next/sound/isa/gus/gus_mixer.c`
- Mixer/control support for native GF1 latch bits and optional ICS2101 external mixer chips.
- `GF1_SINGLE` and `ICS_DOUBLE` generate ALSA controls. Non-ICS cards expose simple switch bits from `mix_cntrl_reg`; ICS cards expose stereo gain registers stored in `gus->gf1.ics_regs` and written through `MIXCNTRLPORT/MIXDATAPORT`.
- `snd_gf1_new_mixer()` selects the correct control set, annotates mixer component names, and suppresses some controls for ESS-based GUS Extreme variants.
- Integration role: board drivers call this after core init to add synthesizer-side controls alongside codec mixers.
- Risks/study notes: ICS left/right channel flipping is hardware-revision-specific (`ics_flipped`); mixer naming is later rewritten by board-specific frontends, so follow-on control renames matter.
