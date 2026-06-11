# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_4_0_sdm845.h

Source group: `group-001712-2ebb784eee8a`
Grouped report: `Docs/researches/groups/group-001712-2ebb784eee8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_4_0_sdm845.h`
Purpose: MDSS 4.0 catalog for SDM845, a major modern baseline with full 4-VIG/4-DMA composition, 4 DSPPs, 4 DSCs, split-display CTLs, and DP MST-style paired interfaces.

Important symbols/configuration:
- `sdm845_dpu_caps` includes all major modern flags plus 11 blend stages.
- Control block sizes grow to `0xe4` and carry interrupt start indices.
- Sub-blocks move to `qseed3_1_3`, `sdm845_lm_sblk`, `sdm845_dspp_sblk`, `sdm845_pp_sblk`.
- `dpu_sdm845_cfg` uses `sdm845_vbif`.

Dependencies/integration:
- This header is reused heavily by later derivative catalogs for sub-block definitions, perf tables, interfaces, and pingpongs.

Risks:
- Because many later SoCs inherit pieces from here, any misunderstanding of SDM845 shared blocks propagates widely.
- Split-display support is per-CTL and not universal.

Study notes:
- This is the key template for many 4.x–6.x Snapdragon display variants.
