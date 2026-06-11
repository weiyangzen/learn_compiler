# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcie-qhp.h

Source group: `group-002981-db3f5d54df73`
Grouped report: `Docs/researches/groups/group-002981-db3f5d54df73_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-pcie-qhp.h`
- Purpose: constant header for QHP-style PCIe Gen3 COM, lane, and PCS register offsets.
- Important symbols: COM PLL/SSC/clock-control registers, extensive lane analog/equalization/UCDR/sigdet controls, and PCS TX magnitude/power-state configuration registers.
- Dependencies/integration: not referenced by the visible `phy-qcom-qmp-pcie-msm8996.c`, so it likely serves other Qualcomm PCIe PHY drivers in the same subtree.
- Risks: very large raw offset surface with no helper macros for fields; easy to mis-program without table-driven structure on the caller side.
- Study notes: unlike the smaller DP offset headers, this one captures a broad analog tuning space, which usually implies the corresponding driver will be heavily data-table based.
