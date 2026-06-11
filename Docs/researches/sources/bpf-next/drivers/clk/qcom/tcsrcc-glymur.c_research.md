# Research: sources/bpf-next/drivers/clk/qcom/tcsrcc-glymur.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-glymur.c`
Purpose: Similar TCSR reference-clock controller for Glymur, covering eDP, multiple PCIe ports, USB2/USB3/USB4 reference outputs.

Important symbols/configuration: Thirteen `clk_branch` gates, all with `BRANCH_HALT_DELAY`, are published in `tcsr_cc_glymur_clocks[]`. Despite many extra includes, the visible implementation uses only branch clocks and a simple MMIO regmap (`max_register = 0x94`).

Dependencies/integration: Standard `qcom_cc_probe` platform integration with DT bindings `qcom,glymur-tcsr.h`.

Risks: The include list suggests this may have been copied from a heavier template; unused includes are harmless but make the file look more complex than it is. As with other TCSRCC files, correctness hinges on register offsets.

Study notes: The core pattern is identical to other TCSR drivers; the variation is just endpoint count and address layout.
