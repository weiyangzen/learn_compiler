# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-designware-host.c

Source group: `group-002947-0831458157d8`
Grouped report: `Docs/researches/groups/group-002947-0831458157d8_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-designware-host.c`
Provides the generic root-port side of the DWC stack: MSI domain creation/dispatch, config-space access strategies, ECAM support, iATU window layout, RC setup, suspend/resume, and host bridge bring-up/teardown. Important symbols are MSI plumbing (`dw_pcie_allocate_domains()`, `dw_pcie_msi_host_init()`, chained ISR), config ops (`dw_pcie_ops`, `dw_child_pcie_ops`, `dw_pcie_ecam_ops`), resource discovery (`dw_pcie_host_get_resources()`), RC init (`dw_pcie_setup_rc()`), and power transitions (`dw_pcie_suspend_noirq()`, `dw_pcie_resume_noirq()`); it depends on the core DWC helpers, PCI host bridge core, IRQ domains, and DT bus/resource windows. Integration role is “generic RC controller brain” for platform drivers; main risks are outbound window exhaustion, special-case sharing of cfg0/I/O windows, mixed ECAM/non-ECAM behavior, and suspend paths that deliberately continue after some link-state errors.
