# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_8_0_sc8280xp.h

Source group: `group-001713-882c719091fa`
Grouped report: `Docs/researches/groups/group-001713-882c719091fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_8_0_sc8280xp.h`
Purpose: catalog for SC8280XP MDSS 8.0, modeling a high-end multi-display DPU.

Important symbols/configuration: 6 CTLs, 8 SSPPs, 6 mixers, 4 DSPPs, 6 pingpongs, 3 merge-3d blocks, 6 DSC slices, and 9 interfaces; interfaces expose several DP controllers and explicit MST-paired interfaces; mixer/SSPP lengths grow versus 7.x parts; perf tables switch to `sc8180x_qos_*`.

Dependencies: builds on shared sblocks and formats from older Qualcomm catalogs, but introduces a larger interface matrix and more DSC capacity; still uses `dpu_cdm_5_x` and `sdm845_vbif`.

Integration role: defines a topology capable of multiple DP outputs, MST pairing, and triple DCE groups; encoder code will rely on these counts when mapping physical encoders, DSCs, and pingpongs.

Risks: interface/controller comments matter because multiple INTF IDs share controller IDs for MST; more DSC blocks increase the chance of resource-allocation or flush-mask mismatches; no writeback block is declared here, so clone/CWB use cases differ from related parts.

Study notes: this file is the first in the set where interface inventory becomes a core feature rather than a simple output list.
