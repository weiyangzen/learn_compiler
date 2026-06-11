# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_4_1_sdm670.h

Source group: `group-001712-2ebb784eee8a`
Grouped report: `Docs/researches/groups/group-001712-2ebb784eee8a_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/catalog/dpu_4_1_sdm670.h`
Purpose: MDSS 4.1 catalog for SDM670, mostly a partial override layer on top of SDM845 definitions.

Important symbols/configuration:
- Defines only SoC-specific `mdp`, `sspp`, `lm`, `dspp`, `dsc`, and version; it reuses `sdm845_ctl`, `sdm845_pp`, `sdm845_intf`, and `sdm845_perf_data`.
- SSPP set is reduced to 2 VIGs and 3 DMA-family blocks.

Dependencies/integration:
- Strong dependency on `dpu_4_0_sdm845.h` symbols being visible in the same translation unit or include chain.
- Final config is effectively “SDM845 with a smaller resource table.”

Risks:
- `sspp_1` uses `.clk_ctrl = DPU_CLK_CTRL_VIG0` instead of `VIG1`; that looks like a visible copy/paste bug.
- This header is incomplete on its own by design; include-order assumptions matter.

Study notes:
- Treat this as an overlay catalog, not a standalone specification.
