# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_12_2_glymur.h

Source group: `group-001712-2ebb784eee8a`
Grouped report: `Docs/researches/groups/group-001712-2ebb784eee8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_12_2_glymur.h`
Purpose: DPU catalog for Glymur/MDSS 12.2, a larger multi-output design derived from SM8750 with more CTLs, DSPPs, interfaces, and a reduced CWB pingpong set.

Important symbols/configuration:
- 8 CTLs, 8 mixers, 8 DSPPs, 8 DSI/DP interfaces, 4 merge-3d blocks, 8 DSC endpoints.
- `glymur_intf[]` exposes multiple DP controllers and explicit MST pairings (`intf_0/3`, `intf_4/8`, `intf_6/7`).
- Uses `sm8750_*` sblks for mixers/DSPPs/DSCs.

Dependencies/integration:
- Built as another static `dpu_mdss_cfg`, reusing `dpu_cdm_5_x`, `sc7280_pp_sblk`, and older QoS tables.
- Shares a lot of structure with `sm8750`, but not all block counts match.

Risks:
- `dpu_glymur_cfg` also sets `.cwb = sm8650_cwb` instead of the local `glymur_cwb`; visible mismatch.
- Only two CWB pingpong blocks are declared, while four `glymur_cwb[]` entries exist; study intended CWB topology carefully before assuming 1:1 mapping.
- Many DP interfaces/controllers increase routing complexity; failures will likely be topology-specific.

Study notes:
- This file is useful for understanding how the catalog scales to high-port-count systems without changing the overall schema.
