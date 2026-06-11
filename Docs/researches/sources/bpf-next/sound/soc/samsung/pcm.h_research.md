# Research: sources/bpf-next/sound/soc/samsung/pcm.h

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/samsung/pcm.h`
Purpose: small public interface for Samsung PCM machine drivers. Key symbols: `S3C_PCM_CLKSRC_{PCLK,MUX}` and `S3C_PCM_SCLK_PER_FS`. Dependencies/integration: used by `pcm.c` and `smdk_wm8994pcm.c` to configure controller clocks/dividers. Risks/study notes: minimal header, but these IDs act as the controller API surface for machine drivers.
