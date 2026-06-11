# Research: sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-ep.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence-ep.c`
- Purpose: Cadence endpoint-controller implementation backing the Linux `pci_epc` API.
- Important symbols: BAR programming (`cdns_pcie_ep_set_bar/clear_bar`), outbound window management (`map_addr/unmap_addr`), MSI/MSI-X/INTx setup and raise paths, SR-IOV VF function translation, endpoint start (`cdns_pcie_ep_start()`), and exported setup/disable entry points.
- Dependencies/integration: sits on `struct cdns_pcie_ep`, talks to Cadence LM/AT registers, allocates IRQ-trigger memory through `pci_epc_mem_*`, exposes `pci_epc_ops`, and optionally applies quirks like detect-quiet delay or FLR disable.
- Risks/study notes: region 0 is reserved for interrupt writes, so outbound window pressure matters. MSI/MSI-X delivery depends on host-programmed capability state and writes into mapped CPU memory that emits TLPs; incorrect region reuse would break interrupts. VF handling is limited in places, e.g. only VF#1 gets `deviceid` programming in `write_header()`.
