# Research: sources/bpf-next/sound/soc/codecs/tfa989x.c

Source group: `group-004323-7ce940f9dab6`
Grouped report: `Docs/researches/groups/group-004323-7ce940f9dab6_research.md`

## `sources/bpf-next/sound/soc/codecs/tfa989x.c`
- Purpose: ASoC I2C driver for several TFA989x revisions (`9890/9895/9897`), with revision-specific init sequences and an explicit “DSP bypass” mode to use the amplifier without proprietary DSP firmware.
- Important symbols/config: `struct tfa989x_rev` selects `init()` by OF match data; `tfa989x_dsp_bypass()` clears DSP-related routing and configures direct I2S input; `tfa989x_find_sample_rate()` and `tfa989x_hw_params()` program sample-rate bits only for 8-48 kHz/16-bit playback.
- Dependencies/integration: uses regulator `vddd`, optional `rcv` GPIO, `regmap` with writeable/volatile filters, one playback DAI, and revision-specific probe logic driven only by OF match data.
- Risks/study notes: the driver intentionally bypasses undocumented CoolFlux DSP functionality, so volume/speaker optimization features are absent by design; hidden-register magic in `tfa9890_init()` is opaque and revision-sensitive; the `Mode` control is added for `TFA9897` even if the optional `rcv` GPIO is absent, which makes GPIO-backed mode switching worth auditing; no non-OF device ID table is present.
