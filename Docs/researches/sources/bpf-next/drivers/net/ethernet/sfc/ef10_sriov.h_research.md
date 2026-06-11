# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef10_sriov.h

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef10_sriov.h`
- Purpose: EF10 SR-IOV declarations plus PF-side cached VF state definition.
- Key symbols: `struct ef10_vf` stores VF-associated `efx`, `pci_dev`, `vport_id`, assignment flag, MAC, and VLAN; declarations for SR-IOV config/init/fini, VF admin operations, and vswitch/vadaptor helpers.
- Dependencies: includes `net_driver.h`; relies on Linux Ethernet constants for `ETH_ALEN`.
- Integration role: shared contract between SR-IOV control paths and other EF10 management code.
- Risks: `efx_ef10_sriov_wanted()` is currently hardcoded `false` in this subset, so callers relying on it must understand that VF/RSS resource gating is effectively disabled here.
- Study notes: use this file to map the high-level responsibilities before diving into the much larger `ef10_sriov.c`.
