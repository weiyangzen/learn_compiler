# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_13_0_kaanapali.h

Source group: `group-001712-2ebb784eee8a`
Grouped report: `Docs/researches/groups/group-001712-2ebb784eee8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_13_0_kaanapali.h`
Purpose: MDSS 13.0 catalog for Kaanapali, with a new address map, new pingpong/CDM generation, and enlarged resource ranges.

Important symbols/configuration:
- All major block bases move far upward (e.g. mixers around `0x103000`, interfaces around `0x18d000`).
- SSPP lengths shrink to `0x84`, implying newer register packing around `dpu_vig_sblk_qseed3_3_5`.
- Uses `kaanapali_pp_sblk` and `dpu_cdm_13_x`, distinguishing it from earlier 5.x CDM-based platforms.
- Perf QoS tables switch to `kaanapali_qos_*`.

Dependencies/integration:
- Still reuses `sm8750_lm_sblk`, `sm8750_dspp_sblk`, `sm8750_dsc_sblk_*`, and `sm8650_vbif`.
- `dpu_kaanapali_cfg` is the top-level selector object.

Risks:
- `.cwb = sm8650_cwb` is again a visible mismatch against local `kaanapali_cwb`; likely another catalog assembly bug.
- New base map plus reused older sblks is a combination worth validating carefully in bring-up.
- License tag differs (`GPL-2.0-only OR BSD-2-Clause`), which matters for provenance tracking.

Study notes:
- This file marks a real generational shift: new CDM generation, new pp sblk, and substantially different physical register layout.
