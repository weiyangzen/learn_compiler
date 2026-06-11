# Research: sources/bpf-next/drivers/clk/qcom/tcsrcc-nord.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-nord.c`
Purpose: Nord TCSR reference-clock controller for DP RX/TX blocks, PCIe, UFS, multiple USB ports, and UX SGMII lanes.

Important symbols/configuration: Fifteen `clk_branch` gates expose one bit each, again using `BRANCH_HALT_DELAY`. Address spacing is wide and segmented (`0x8`, `0x1008`, `0x3008`, `0xa008`...), reflecting separate TCSR subregions. All clocks are collected in `tcsr_cc_nord_clocks[]`.

Dependencies/integration: Standard QCOM CC platform driver with `qcom,nord-tcsrcc.h` binding IDs.

Risks: The file is mechanically simple but easy to get wrong because the offsets are sparse and nonuniform. Large `max_register` is necessary even though only a few registers are touched.

Study notes: Another pure “distribution enable” controller; the interesting point is the noncontiguous register layout, not the clock structures themselves.
