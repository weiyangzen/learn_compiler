# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_3_3_sdm630.h

Source group: `group-001712-2ebb784eee8a`
Grouped report: `Docs/researches/groups/group-001712-2ebb784eee8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_3_3_sdm630.h`
Purpose: MDSS 3.3 catalog for SDM630, a lower-end derivative of the msm8998/sdm660-era design.

Important symbols/configuration:
- 1 VIG, 3 DMA-family SSPPs, 2 mixers, 2 pingpongs, 1 DSPP, DP + single DSI interface.
- Uses the same qseed3_1_2 VIG block and msm8998/SDM845-era sub-block descriptors.
- Perf bandwidth is cut to `4100000`.

Dependencies/integration:
- Shares `msm8998_vbif`, `dpu_cdm_1_x_4_x`, and msm8998 QoS tables with nearby 3.x parts.

Risks:
- Like MSM8917, this reduced topology gives little redundancy; pairings are implicit and sparse.
- `has_3d_merge = true` in caps again appears without explicit merge-3d block modeling in this older schema.

Study notes:
- Another example where caps can overstate feature resemblance relative to the much smaller instantiated block set.
