# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v8.h

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v8.h`
- Purpose: v8.x register/layout updates for multi-plane decoded frame buffers and revised encoder/decoder scratch sizing.
- Important symbols: first/second/third plane DPB size/stride/address registers, display/decoded plane address registers, `S5P_FIMV_D_ALIGN_PLANE_SIZE_V8`, `MFC_VERSION_V8`, and v8-specific scratch/ME/TMV size macros.
- Dependencies/integration: pulled into v10/v12 through include chaining; decoder logic in `s5p_mfc_dec.c` adapts raw output format defaults based on `IS_MFCV8_PLUS`.
- Risks/study notes: v8 changes decoded frame address semantics from older luma/chroma pairs to plane-specific registers, so call-site register selection is version-sensitive.
