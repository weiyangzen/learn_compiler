# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_12_4_eliza.h

Source group: `group-001712-2ebb784eee8a`
Grouped report: `Docs/researches/groups/group-001712-2ebb784eee8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_12_4_eliza.h`
Purpose: reduced MDSS 12.4 catalog for Eliza, with smaller block counts and much lower bandwidth ceilings than the flagship 12.x parts.

Important symbols/configuration:
- 4 CTLs, 2 VIG + 4 DMA SSPPs, 4 mixers, 3 DSPPs, 4 primary pingpongs plus 4 CWB pingpongs, 4 merge-3d blocks, 3 DSC endpoints, 4 interfaces.
- Perf profile is notably lower: `max_bw_low = 6800000`, `max_bw_high = 14200000`, `min_dram_ib = 1600000`.
- Keeps `sm8750_*` block descriptors for LM/DSPP/DSC.

Dependencies/integration:
- Final `dpu_eliza_cfg` plugs into the common catalog framework and reuses `sm8650_vbif`.

Risks:
- DSPP count is 3 while mixer count is 4; `lm_3` has no `dspp`, so any code assuming full LM→DSPP coverage would be wrong.
- The final `eliza_intf[]` entry lacks a trailing comma; valid C, but easy to misread during edits.

Study notes:
- Good example of the same generation schema being scaled down aggressively for a lower-tier part.
