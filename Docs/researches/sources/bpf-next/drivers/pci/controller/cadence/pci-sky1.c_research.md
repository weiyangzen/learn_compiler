# Research: sources/bpf-next/drivers/pci/controller/cadence/pci-sky1.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pci-sky1.c`
- Purpose: CIX SKY1 host-mode Cadence HPA wrapper.
- Important symbols: `struct sky1_pcie`, `sky1_pcie_resource_get()`, link ops using strap/status registers, ECAM setup via `pci_ecam_create()`, and `cdns_pcie_hpa_host_setup()`.
- Dependencies/integration: combines generic ECAM config ops with Cadence HPA host library, supplies SoC-specific register bank offsets through `struct cdns_plat_pcie_of_data`, and marks `rc->ecam_supported = 1` plus `rc->no_inbound_map = 1`.
- Risks/study notes: resource naming is part of the contract (`reg`, `cfg`, `rcsu_strap`, `rcsu_status`, `msg`). Because inbound mapping is disabled, DMA/address-translation behavior is intentionally more constrained than generic Cadence host setups.
