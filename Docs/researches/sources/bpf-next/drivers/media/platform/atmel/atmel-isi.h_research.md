# Research: sources/bpf-next/drivers/media/platform/atmel/atmel-isi.h

Source group: `group-002182-97a4394f1639`
Grouped report: `Docs/researches/groups/group-002182-97a4394f1639_research.md`

## `sources/bpf-next/drivers/media/platform/atmel/atmel-isi.h`
- Purpose: hardware ABI header for the Atmel ISI block, defining register offsets, bitfields, DMA control bits, and platform data flags used by `atmel-isi.c`.
- Important symbols: `ISI_CFG1`/`ISI_CFG2`/`ISI_CTRL`/`ISI_STATUS`/DMA register offsets; format-related swap/grayscale/full-mode bits; interrupt/status bits like `ISI_SR_CXFR_DONE` and `ISI_SR_PXFR_DONE`; `struct isi_platform_data` for bus polarity, embedded sync, bus width, and frame-rate divider settings.
- Integration role: isolates low-level register definitions from driver logic and documents the programming model expected by the ISR and setup code.
- Study note: masks/offsets imply 11-bit image size fields and separate preview/codec DMA channels, which explains the split flow in `atmel-isi.c`.
