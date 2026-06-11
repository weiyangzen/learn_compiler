# Research: sources/bpf-next/sound/soc/renesas/hac.c

Source group: `group-004379-9189ecc6a014`
Grouped report: `Docs/researches/groups/group-004379-9189ecc6a014_research.md`

## `sources/bpf-next/sound/soc/renesas/hac.c`
- Purpose: SuperH HAC AC97 DAI/component driver for SH7760/SH7780.
- Key symbols: low-level AC97 transaction helpers `hac_ac97_read()`, `hac_ac97_write()`, warm/cold reset routines, and `hac_hw_params()` which toggles 16-bit vs 20-bit DMA mode bits in `HACACR`.
- Integration: registers one or two DAIs (`hac-dai.0`, optional `.1`) and globally installs `snd_soc_set_ac97_ops(&hac_ac97_ops)` at probe time.
- Dependencies: direct MMIO through fixed base addresses, AC97 bus core, ALSA SoC AC97 component support.
- Risks / study notes: file explicitly documents a structural limitation: only the first AC97 unit is really usable because read/write callbacks lack unit context; read/write paths disable local IRQs and use busy waits, so latency sensitivity is high.
