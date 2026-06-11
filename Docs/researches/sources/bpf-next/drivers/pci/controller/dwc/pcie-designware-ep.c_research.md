# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-designware-ep.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-designware-ep.c`
Implements the generic DesignWare endpoint-side EPC operations: config header writes, BAR programming/clearing, inbound/outbound iATU setup, MSI/MSI-X raising, link notifications, and EP resource/init/deinit. Key state lives in `struct dw_pcie_ep`, per-function `struct dw_pcie_ep_func`, `epc_ops`, BAR helpers (`dw_pcie_ep_set_bar*`, `dw_pcie_ep_clear_ib_maps()`), IRQ helpers (`dw_pcie_ep_raise_msi_irq()`, `dw_pcie_ep_raise_msix_irq()`), and non-sticky reinit (`dw_pcie_ep_init_non_sticky_registers()`); it depends heavily on DBI/iATU primitives from the core file and Linux EPC/EPF APIs. Integration-wise this is the common EP backend glue drivers reuse; notable risks are BAR reconfiguration semantics that preserve host-assigned addresses, submap validation/alignment constraints, persistent MSI outbound iATU reuse, and per-function bookkeeping leaks if callers violate the expected `set_bar()`/`clear_bar()` flow.
