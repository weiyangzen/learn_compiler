# Research: sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence.c

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/controller/cadence/pcie-cadence.c`
- Purpose: core Cadence family helpers independent of specific host/EP wrappers.
- Important symbols: capability scanners (`cdns_pcie_find_capability/ext_capability`), generic link status and detect-quiet tuning, LGA outbound-region helpers, region reset, PHY lifecycle (`init/enable/disable`), and shared suspend/resume PM ops.
- Dependencies/integration: uses `PCI_FIND_NEXT_CAP` helpers from PCI core, generic PHY framework, optional `cpu_addr_fixup`, and exported PM ops consumed by the platform glue.
- Risks/study notes: `cdns_pcie_init_phy()` creates stateless device links to PHY devices and manually unwinds them on error, so lifetime pairing matters. Address-sized read/write helpers warn on misalignment and emulate sub-dword accesses through 32-bit RMW.
