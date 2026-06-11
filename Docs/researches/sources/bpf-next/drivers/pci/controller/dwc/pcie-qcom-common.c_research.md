# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-qcom-common.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-qcom-common.c`
Provides Qualcomm-shared tuning helpers, not a standalone driver: one programs equalization defaults across supported data rates, the other programs Gen4 lane margining registers for 16 GT/s. Key symbols are `qcom_pcie_common_set_equalization()` and `qcom_pcie_common_set_16gt_lane_margining()`, both operating directly on DWC DBI registers defined in the common header. Integration role is reusable silicon-family policy layered above generic DWC setup; risks are hard-coded magic tuning values and silent skipping beyond 32 GT/s.
