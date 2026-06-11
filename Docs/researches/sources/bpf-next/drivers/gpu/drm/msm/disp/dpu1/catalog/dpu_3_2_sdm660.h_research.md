# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_3_2_sdm660.h

Source group: `group-001712-2ebb784eee8a`
Grouped report: `Docs/researches/groups/group-001712-2ebb784eee8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_3_2_sdm660.h`
Purpose: MDSS 3.2 catalog for SDM660, a trimmed msm8998-like design with fewer VIGs and no HDMI interface in the visible catalog.

Important symbols/configuration:
- 2 VIGs, 3 DMA-family SSPPs, 4 mixers (LM_0/1 and LM_2/5), 4 pingpongs, 2 DSCs, 2 DSPPs, DP + dual DSI interfaces.
- Reuses msm8998 sub-blocks and QoS tables nearly wholesale.
- Perf `min_core_ib` is higher than msm8998 (`3100000`).

Dependencies/integration:
- Top-level config `dpu_sdm660_cfg` points at `msm8998_vbif` and `dpu_cdm_1_x_4_x`.

Risks:
- Since this is largely a reduction of MSM8998, validation should focus on removed resources and whether software assumptions still match reduced block counts.

Study notes:
- Compare against `dpu_3_0_msm8998.h`; this file mostly deletes hardware rather than redefining the schema.
