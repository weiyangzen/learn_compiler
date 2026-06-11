# Research: sources/bpf-next/sound/drivers/opl4/opl4_mixer.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl4/opl4_mixer.c`
Purpose: exposes two ALSA mixer controls for OPL4 FM and wavetable playback attenuation.

Key symbols/config: shared `snd_opl4_ctl_{info,get,put}` operate on chip registers named in `private_value`; controls are `FM Playback Volume` and `Wavetable Playback Volume`; `snd_opl4_create_mixer()` appends `,OPL4` to `card->mixername`.

Dependencies: ALSA control API plus OPL4 register read/write helpers.

Integration role: lightweight mixer frontend for the OPL4’s on-chip FM/PCM mix registers.

Risks/study notes: control values are inverted (`7 - regbits`) to present a user-facing increasing volume scale; mixer-name concatenation assumes an initialized and sufficiently sized destination string.
