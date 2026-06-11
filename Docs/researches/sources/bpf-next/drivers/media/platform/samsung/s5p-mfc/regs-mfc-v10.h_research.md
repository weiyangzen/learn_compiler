# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v10.h

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/regs-mfc-v10.h`
- Purpose: register extensions and size formulas for MFC v10.x, layered on top of v8 definitions.
- Important symbols: new HEVC/temporal-layer registers (`S5P_FIMV_E_HEVC_*`, `S5P_FIMV_E_NUM_T_LAYER_V10`), context/CPB limits, codec IDs for `HEVC_DEC`, `VP9_DEC`, `HEVC_ENC`, and ME buffer sizing macros such as `ENC_V100_HEVC_ME_SIZE`.
- Dependencies/integration: included through `s5p_mfc_common.h`; consumed by v6-style command/ops code when `variant->version` is `0xA0`.
- Risks/study notes: buffer formulas are ABI-critical for firmware interaction; bad rounding/alignment would cause memory corruption rather than a clean software failure.
