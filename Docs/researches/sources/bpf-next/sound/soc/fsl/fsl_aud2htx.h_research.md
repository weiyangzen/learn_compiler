# Research: sources/bpf-next/sound/soc/fsl/fsl_aud2htx.h

Source group: `group-004352-527924e877a5`
Grouped report: `Docs/researches/groups/group-004352-527924e877a5_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_aud2htx.h`
- Purpose: register map, format mask, constants, and private struct for the AUD2HTX driver.
- Important symbols: `FSL_AUD2HTX_FORMATS`, MMIO offsets `AUD2HTX_CTRL`..`AUD2HTX_IRQ_MASK`, bit masks for enable/data-enable/watermarks/IRQ masking, and `struct fsl_aud2htx`.
- Dependencies: ALSA format bit macros and generic kernel types; consumed only by `fsl_aud2htx.c` in the provided subset.
- Integration role: internal ABI for the AUD2HTX regmap programming and DMA setup.
- Risks: the mask macros are width/shift helpers with hand-rolled expressions; they work for the visible widths but are easy to misuse compared with `GENMASK`.
- Study notes: the driver uses only a small subset of these definitions: control enable, extended control watermark fields, IRQ mask bits, and `AUD2HTX_WR` for DMA target address.
