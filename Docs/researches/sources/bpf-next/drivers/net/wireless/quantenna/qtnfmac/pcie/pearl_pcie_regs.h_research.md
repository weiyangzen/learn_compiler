# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/pearl_pcie_regs.h

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/pcie/pearl_pcie_regs.h`
This file is the Pearl MMIO register map and bitfield catalog for HDP, HHBM, PCIe interrupt status, and host interrupt generation. Its role is to give `pearl_pcie.c` symbolic access to hardware offsets and masks. The main study point is that these are raw silicon bindings, so even apparently minor naming/offset issues are correctness-critical.
