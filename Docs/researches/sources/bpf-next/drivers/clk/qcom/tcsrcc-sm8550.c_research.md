# Research: sources/bpf-next/drivers/clk/qcom/tcsrcc-sm8550.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-sm8550.c`
Purpose: TCSR reference-clock controller shared by SM8550 and SAR2130P, with slightly different clock catalogs.

Important symbols/configuration: Six branch gates exist in the source, but `tcsr_cc_sar2130p_clocks[]` exposes only the PCIe and USB entries, while `tcsr_cc_sm8550_clocks[]` also exposes UFS and UFS pad clocks. Match data stores the chosen descriptor. Probe maps registers with `qcom_cc_map()`.

Dependencies/integration: Uses match-data-driven selection between two `qcom_cc_desc` tables and registers through `qcom_cc_really_probe`.

Risks: Probe always calls `qcom_cc_really_probe(&pdev->dev, &tcsr_cc_sm8550_desc, regmap)` even when the match data pointed to `tcsr_cc_sar2130p_desc`. That means SAR2130P gets the SM8550 clock catalog after using the SAR2130P map descriptor for mapping, which looks like a real bug or at minimum an inconsistency. `tcsr_pcie_0_clkref_en` also lacks explicit parent data unlike the other branches.

Study notes: The notable study point here is the match-data bug pattern: separate descriptors are defined, but only one is actually used for final registration.
