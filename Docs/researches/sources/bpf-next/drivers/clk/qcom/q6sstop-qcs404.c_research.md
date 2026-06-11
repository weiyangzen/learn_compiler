# Research: sources/bpf-next/drivers/clk/qcom/q6sstop-qcs404.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/q6sstop-qcs404.c`
Purpose: QCS404 Q6 subsystem top clock-controller driver. It exposes two register regions under one device: a main Q6SSTOP CC block and a TCSR block, each with its own `qcom_cc_desc`.

Important symbols/configuration: The main clocks are simple branch gates such as `lcc_q6ss_axim_cbc_clk`, `lcc_q6ss_ahbm_cbc_clk`, and `lcc_q6ss_bcr_sleep_clk`; `Q6SSTOP_BCR_RESET` is the only reset in the visible map. `tcsr_lcc_csr_cbcr_clk` is registered through the separate `tcsr_qcs404_desc`. Probe uses `qcom_cc_probe_by_index(pdev, 1, ...)` and then `qcom_cc_probe_by_index(pdev, 0, ...)`, so device resources are expected in indexed order.

Dependencies/integration: Depends on PM runtime and PM clock helpers. It explicitly creates a PM clock domain, adds the interface clock via `pm_clk_add(&pdev->dev, NULL)`, resumes runtime PM, then registers both clock-controller sub-blocks.

Risks: `q6sstop_regmap_config.name` is mutated globally during probe before each indexed registration, which is simple but not ideal if multiple instances ever appear. Probe order depends on DT resource indexing being stable. Runtime-PM bring-up is mandatory for register access; failures there block the whole controller.

Study notes: This file is a compact example of a single Linux device registering multiple QCOM CC domains. The interesting detail is not the clocks themselves, but the two-descriptor probe flow and the explicit PM-runtime sequencing around it.
