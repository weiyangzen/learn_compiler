# Research: sources/bpf-next/sound/soc/fsl/fsl_esai.h

Source group: `group-004353-e05e800aaf80`
Grouped report: `Docs/researches/groups/group-004353-e05e800aaf80_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_esai.h`
- Purpose: ESAI register definitions and bitfield macros used by the DAI driver.
- Important symbols/config: `REG_ESAI_*` register map, `REG_ESAI_x*()` direction helpers, clock source IDs (`ESAI_HCKT_FSYS`, etc.), divider encoders (`ESAI_xCCR_xPSR/xPM/xFP`), slot mask encoders, FIFO enable/reset macros, and sample-width packing macro `ESAI_xCR_xSWS(s, w)`.
- Dependencies/integration: consumed by `fsl_esai.c` to translate ALSA format/clock/TDM settings into register writes. The macro layer encodes many hardware-specific off-by-one transformations.
- Risks/study notes: several macros are non-obvious encodings rather than plain shifts, especially `xSWS`, `xFCR_TE/RE`, and divider setters; this header is effectively the hardware programming model, so auditing callsites usually requires checking the encoded semantics here first.
