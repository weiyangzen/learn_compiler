# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-designware.h

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-designware.h`
Defines the DWC internal ABI: register offsets/bitfields, capability/version helpers, main data structures (`dw_pcie`, `dw_pcie_rp`, `dw_pcie_ep`, `dw_pcie_ep_func`), ops tables, and the inline DBI/EP accessor layer. Especially important are ATU/MSI/eDMA register macros, capability bits (`REQ_RES`, `IATU_UNROLL`, `CDM_CHECK`), EP feature macro `DWC_EPC_COMMON_FEATURES`, and the conditional host/EP API declarations gated by Kconfig. Integration-wise this is the contract all `.c` files in this subset share; study notes: many behavior decisions are implicit in fields here (`use_imsi_rx`, `cfg0_io_shared`, `use_parent_dt_ranges`, `bar_to_atu[]`), so misinitializing them changes generic code behavior significantly.
