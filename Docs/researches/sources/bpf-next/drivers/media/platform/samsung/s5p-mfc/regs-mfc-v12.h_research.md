# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v12.h

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v12.h`
- Purpose: v12.x incremental header on top of v10, mainly adjusting buffer sizes, limits, and alignment for newer hardware.
- Important symbols: `MFC_VERSION_V12`, `MAX_CPB_SIZE_V12`, `S5P_FIMV_CODEC_VP9_ENC`, `MFC_CHROMA_PAD_BYTES_V12`, `S5P_FIMV_D_ALIGN_PLANE_SIZE_V12`, and `ENC_V120_*` aligned ME-size macros.
- Dependencies/integration: selected via DT match data in `s5p_mfc.c` for `"tesla,fsd-mfc"` and used through common variant tables.
- Risks/study notes: unlike older variants, v12 reloads firmware every run in control code; this header supplies the corresponding memory geometry assumptions.
