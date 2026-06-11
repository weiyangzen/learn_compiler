# Research: sources/bpf-next/drivers/clk/qcom/tcsrcc-sm8750.c

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/tcsrcc-sm8750.c`
Purpose: SM8750 TCSR reference-clock controller with four simple enables.

Important symbols/configuration: Branch gates for PCIe0, UFS, USB2, and USB3, using `BRANCH_HALT_DELAY`. Register space is very compact (`0x0`, `0x1000`, `0x2000`, `0x3000`).

Dependencies/integration: Standard QCOM CC platform probe and `qcom,sm8750-tcsr.h` IDs.

Risks: `tcsr_pcie_0_clkref_en` again omits explicit parent data unlike the others. Otherwise the file is almost entirely table-driven.

Study notes: This is the stripped-down version of the TCSRCC pattern and is useful as a baseline when comparing with larger per-SoC TCSR drivers.
