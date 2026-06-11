# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-qcom-common.h

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-qcom-common.h`
Tiny header exporting the Qualcomm shared tuning helpers and forward-declaring `struct dw_pcie`. Its integration role is simply to expose those helpers to Qualcomm glue drivers without pulling more internals; study note: this header intentionally carries no policy or register definitions of its own, so the real behavior lives entirely in the `.c` file and shared DWC headers.
