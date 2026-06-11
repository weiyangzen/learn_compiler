# Research: sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-regs.h

Source group: `group-002207-ae549b6e212a`
Grouped report: `Docs/researches/groups/group-002207-ae549b6e212a_research.md`

## `sources/bpf-next/drivers/media/platform/rockchip/rkisp1/rkisp1-regs.h`
Purpose: register/bitfield ABI header for RKISP1. It defines the driver’s MMIO contract: control bits, packing/unpacking macros, hardware limits, and absolute register offsets for ISP, resizers, DMA/MI, MIPI, histogram, AFM, LSC, DPF, DPCC, WDR, compand, and related blocks.

Important symbols/configuration:
- Control/mode bits such as `RKISP1_CIF_ISP_CTRL_*`, `RKISP1_CIF_DUAL_CROP_*`, `RKISP1_CIF_RSZ_CTRL_*`, `RKISP1_CIF_ISP_*_ENA`.
- Value packing helpers used directly by programming code: `RKISP1_CIF_ISP_LSC_TABLE_DATA_V10/V12`, `RKISP1_CIF_ISP_GAMMA_VALUE_V12`, `RKISP1_CIF_ISP_HIST_WEIGHT_SET_*`, `RKISP1_CIF_ISP_AWB_GAIN_R_SET`, `RKISP1_CIF_ISP_AFM_WINDOW_X/Y`, `FIELD_PREP` masks for WDR.
- Hardware geometry limits and table sizes for AE/AWB/HST/LSC/DPF.
- Register base maps, e.g. `RKISP1_CIF_ISP_BASE`, `RKISP1_CIF_MI_BASE`, `RKISP1_CIF_ISP_LSC_BASE`, `RKISP1_CIF_ISP_HIST_BASE_V10/V12`.

Dependencies and integration:
- Included by implementation files such as `rkisp1-params.c`, `rkisp1-resizer.c`, and `rkisp1-stats.c`.
- Encodes version split in-place: many v10/v12 register aliases coexist in the same header.

Risks:
- This file is effectively a hardware ABI surface; wrong masks or offsets silently corrupt programming across the whole driver.
- Names are not uniformly versioned; code must choose the correct v10/v12 constant explicitly.
- Some macros represent enable bits, some full field encoders, and some “reserved” masks; misuse is easy if callers assume a uniform convention.

Study notes:
- When reading driver logic, this header is the map from semantic operations to raw MMIO.
- The v10/v12 differences visible here explain most function-pointer indirection in params/stats code.
