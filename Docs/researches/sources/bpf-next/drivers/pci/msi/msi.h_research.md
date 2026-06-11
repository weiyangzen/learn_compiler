# Research: sources/bpf-next/drivers/pci/msi/msi.h

Source group: `group-002958-781c097560c8`
Grouped report: `Docs/researches/groups/group-002958-781c097560c8_research.md`

## `sources/bpf-next/drivers/pci/msi/msi.h`
- Purpose: internal MSI subsystem header shared by the PCI MSI implementation files.
- Important symbols/config: defines `msix_table_size()`, mask/unmask helpers for MSI and MSI-X, `pci_msix_desc_addr()`, `msi_multi_mask()`, public internal prototypes, `enum support_mode`, and legacy-fallback stubs.
- Dependencies/integration/risk: encapsulates descriptor operations and compile-time fallback behavior. Study note: `pci_msix_write_vector_ctrl()` explicitly does not flush or update cached state; callers must handle that.
