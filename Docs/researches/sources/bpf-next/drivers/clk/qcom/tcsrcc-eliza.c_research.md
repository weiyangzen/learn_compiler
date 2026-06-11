# Research: sources/bpf-next/drivers/clk/qcom/tcsrcc-eliza.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-eliza.c`
Purpose: Minimal TCSR clock-reference enable controller for Eliza. It just exposes gate bits that distribute a reference clock to HDMI, PCIe, UFS, and USB consumers.

Important symbols/configuration: Each `clk_branch` (`tcsr_hdmi_clkref_en`, `tcsr_pcie_0_clkref_en`, etc.) gates one register bit and uses `BRANCH_HALT_DELAY`, reflecting delayed hardware settling instead of true halt status. The regmap is tiny (`max_register = 0x1c`).

Dependencies/integration: Standard platform QCOM CC registration via `qcom_cc_probe`; DT binding IDs come from `qcom,eliza-tcsr.h`.

Risks: Very little logic, so errors are almost entirely address/ID mismatches. All branches are modeled as clocks even though they behave more like reference-clock enables; consumers must treat them accordingly.

Study notes: Good example of a “TCSRCC” pattern: no PLLs, no resets, no GDSCs, just simple branch gates standing in for reference-distribution controls.
