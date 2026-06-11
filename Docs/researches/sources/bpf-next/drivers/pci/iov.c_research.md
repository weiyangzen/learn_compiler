# Research: sources/bpf-next/drivers/pci/iov.c

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/iov.c`
- Purpose: SR-IOV core support. It computes VF bus/devfn mappings, manages PF/VF sysfs, scans/adds/removes VFs, enables/disables SR-IOV, sizes VF BARs, restores SR-IOV/VF REBAR state, and exposes exported helpers like `pci_enable_sriov()`, `pci_num_vf()`, `pci_sriov_configure_simple()`.
- Important symbols/config: `struct pci_sriov` is the central state; `pci_iov_set_numvfs()` must reread offset/stride because spec allows them to change with `NumVFs`; sysfs knobs include `sriov_numvfs`, `sriov_totalvfs`, `sriov_drivers_autoprobe`, and VF MSI-X count controls.
- Dependencies/integration/risk: integrates PCI config space, resource management, bus creation/removal, VF sysfs links, arch hooks (`pcibios_sriov_*`), and REBAR. Risk areas are long enable/disable sequences with many rollback points, bus-range/resource sufficiency checks, and dependence on PF driver callbacks for sysfs-triggered reconfiguration.
