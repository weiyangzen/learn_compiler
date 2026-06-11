# Research: sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_inline.h

Source group: `group-003173-402fd471a114`
Grouped report: `Docs/researches/groups/group-003173-402fd471a114_research.md`

## `sources/bpf-next/drivers/scsi/aic7xxx/aic79xx_inline.h`
- Purpose: small OS-shared inline helpers for the AIC79xx driver, mostly mode bookkeeping, SG sizing, and SCB sense-buffer accessors.
- Important symbols: `ahd_name()` exposes `ahd->name`; `ahd_known_modes()`, `ahd_build_mode_state()`, `ahd_extract_mode_state()` cache/pack source and destination sequencer modes; `ahd_sg_size()` selects `struct ahd_dma64_seg` vs `struct ahd_dma_seg` from `AHD_64BIT_ADDRESSING`; `ahd_get_sense_buf()` and `ahd_get_sense_bufaddr()` return SCB-owned autosense storage.
- Dependencies: relies on `struct ahd_softc`, `struct scb`, mode bit macros like `SRC_MODE_SHIFT`, `DST_MODE_SHIFT`, `SRC_MODE`, `DST_MODE`, and SG/sense types defined elsewhere.
- Integration role: this header is the thin bridge used by Linux OSM code and likely core sequencer code to avoid function-call overhead in hot paths like command submission and completion.
- Risks: mode helpers trust callers to provide valid enum values and masks; `ahd_sg_size()` hardwires layout selection to a flag, so flag/segment-type mismatch would corrupt DMA descriptors.
- Study notes: read this together with the core `ahd_set_modes`/`ahd_save_modes` implementations and SG descriptor definitions to understand how per-command DMA state is encoded.
