# Research: sources/bpf-next/sound/soc/meson/aiu-encoder-spdif.c

Source group: `group-004375-44c70251de79`
Grouped report: `Docs/researches/groups/group-004375-44c70251de79_research.md`

## `sources/bpf-next/sound/soc/meson/aiu-encoder-spdif.c`
- Purpose: Playback-side AIU SPDIF encoder programming for sample width, IEC958 channel status words, divider control, and trigger-time hold release.
- Important symbols: `aiu_encoder_spdif_setup_cs_word()` writes consumer channel status words; `aiu_encoder_spdif_hw_params()` sets SPDIF framing mode and MCLK; `aiu_encoder_spdif_hold()` gates output around trigger transitions.
- Dependencies/integration: Uses ALSA IEC958 helpers and `struct aiu` clocks; paired with the SPDIF FIFO and exported through `aiu.c`.
- Risks/study notes: Physical width support is only 16 or 32 bits here. Startup explicitly reparents the SPDIF MCLK mux to a dedicated parent, documenting an assumption that PLL choice remains synchronous enough when sharing data origins.
