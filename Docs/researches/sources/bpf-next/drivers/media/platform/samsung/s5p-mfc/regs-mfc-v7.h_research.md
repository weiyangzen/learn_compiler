# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v7.h

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v7.h`
- Purpose: v7.x delta header extending v6 with VP8 encode support, extra source/encoded-plane address registers, and revised buffer sizing/padding constants.
- Important symbols: `S5P_FIMV_CODEC_VP8_ENC_V7`, `S5P_FIMV_E_SOURCE_*_ADDR_V7`, `S5P_FIMV_E_VP8_*`, `MFC_VERSION_V7`, `MFC_LUMA_PAD_BYTES_V7`, and `S5P_FIMV_SCRATCH_BUF_SIZE_VP8_ENC_V7`.
- Dependencies/integration: transitively included by later register headers; the v6 command path explicitly maps `S5P_MFC_CODEC_VP8_ENC` to the v7 codec ID.
- Risks/study notes: this header is additive rather than standalone; reading it without `regs-mfc-v6.h` misses most of the real register map.
