# Research: sources/bpf-next/sound/core/pcm_iec958.c

Source group: `group-004208-9e7f33201e0f`
Grouped report: `Docs/researches/groups/group-004208-9e7f33201e0f_research.md`

## `sources/bpf-next/sound/core/pcm_iec958.c`
- Purpose: helper functions for constructing and filling IEC958 consumer channel-status bytes from PCM runtime or hw_params.
- Important symbols/configuration: `snd_pcm_create_iec958_consumer_default()` seeds unspecified/default status bytes; `fill_iec958_consumer()` maps sample rate and sample width to AES3 status bits; wrapper APIs exist for both `struct snd_pcm_runtime` and `struct snd_pcm_hw_params`.
- Dependencies: IEC958/AES bit definitions from `sound/asoundef.h`, ALSA PCM runtime and hw_params accessors.
- Integration role: small utility layer for drivers emitting IEC958/SPDIF-like streams. It lets drivers create a default status buffer, then fill in runtime-dependent fields consistently.
- Risks: only known rates and widths are accepted; unsupported values return `-EINVAL`. Width handling treats 32-bit samples as 24-bit word length for channel-status purposes, which is intentional but easy to miss.
- Study notes: the default/fill split is useful: callers can create a standards-compliant base, then overwrite unspecified bits if hardware needs custom values.
