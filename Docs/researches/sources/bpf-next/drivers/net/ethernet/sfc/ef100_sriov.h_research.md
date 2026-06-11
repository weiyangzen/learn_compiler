# Research: sources/bpf-next/drivers/net/ethernet/sfc/ef100_sriov.h

Source group: `group-002637-e2bd55975c64`
Grouped report: `Docs/researches/groups/group-002637-e2bd55975c64_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/ef100_sriov.h`
- Purpose: EF100 SR-IOV function declarations.
- Key symbols: `efx_ef100_sriov_configure()` and `efx_ef100_pci_sriov_disable()`.
- Dependencies: includes `net_driver.h`.
- Integration role: lets generic SR-IOV glue call EF100-specific routines.
- Risks: no feature-detection helpers here; callers must know whether the NIC type supports these operations.
- Study notes: intentionally small header, reflecting the limited EF100 SR-IOV surface in this subset.
