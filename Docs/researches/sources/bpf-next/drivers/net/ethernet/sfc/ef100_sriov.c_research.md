# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_sriov.c

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_sriov.c`
- Purpose: minimal EF100 SR-IOV enable/disable/configure path.
- Key symbols: `efx_ef100_pci_sriov_enable()` enables PCI SR-IOV and optionally creates VF representors when `grp_mae` exists; `efx_ef100_pci_sriov_disable()` blocks disable if VFs are assigned unless forced; `efx_ef100_sriov_configure()` is the netdev-facing entry.
- Dependencies: uses PCI SR-IOV helpers, `struct ef100_nic_data`, VF representor creation/destruction from `ef100_rep.h`, and PF state in `struct efx_nic`.
- Integration role: attached via NIC-type `sriov_configure` hook and ultimately reached from `.sriov_configure` in the PCI driver.
- Risks: partial failure during representor creation triggers cleanup of all reps and SR-IOV disable; `vf_count` is set before `pci_enable_sriov()` and reset only on failure; disable path intentionally leaves SR-IOV enabled if VFs are assigned.
- Study notes: EF100 SR-IOV here is much thinner than EF10; most policy appears to live in representor/MAE code not shown.
