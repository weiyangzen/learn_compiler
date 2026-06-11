# Research: sources/bpf-next/drivers/clk/qcom/lpasscc-sdm845.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/lpasscc-sdm845.c`
- Purpose: LPASS CC driver for SDM845 covering both AON-style LPASS CC branches and QDSP6SS branches across two MMIO regions.
- Important symbols: branch clocks only; `lpass_cc_sdm845_desc` serves the CC region and `lpass_qdsp6ss_sdm845_desc` serves the QDSP region.
- Dependencies: uses `qcom_cc_probe_by_index()` twice; no runtime PM logic in this file.
- Integration role: probe first registers region 0 as `"cc"` containing `lpass_q6ss_ahbm_aon_clk` and `lpass_q6ss_ahbs_aon_clk`, then region 1 as `"qdsp6ss"` with XO/sleep/core clocks.
- Risks: similar to SC7280, QDSP6SS halt status is skipped because reset state prevents reliable readback; any later extension must preserve the region index ABI.
- Study notes: this is the SDM845-era counterpart to `lpasscc-sc7280.c`, but even more minimal.
