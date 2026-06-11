# Research: sources/bpf-next/drivers/media/pci/cx25821/cx25821-medusa-reg.h

Source group: `group-002161-81f1565a5527`
Grouped report: `Docs/researches/groups/group-002161-81f1565a5527_research.md`

## `sources/bpf-next/drivers/media/pci/cx25821/cx25821-medusa-reg.h`
Purpose: dense register map for the Medusa analog front-end/video-decoder/encoder block accessed over I2C. Important symbols: chip-global config registers, per-decoder register ranges (`MODE_CTRL`, `OUT_CTRL1`, etc.), per-encoder `DENC_*`, and convenience aliases like `VDEC_A_BRITE_CTRL`. Dependencies/integration: foundational header for `cx25821-medusa-video.c` and debug/readback code in core. Risks/study: this is documentation-as-code; correctness depends entirely on these offsets, so it is the place to verify magic values written by Medusa setup routines.
