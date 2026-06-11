# Research: sources/bpf-next/drivers/pci/controller/pcie-iproc.h

Source group: `group-002951-0b7a8992c75e`
Grouped report: `Docs/researches/groups/group-002951-0b7a8992c75e_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-iproc.h`
- Purpose: shared public header for the iProc PCIe subsystem.
- Important symbols: `enum iproc_pcie_type` distinguishes BCMA/PAXB/PAXC generations; `struct iproc_pcie_ob` and `struct iproc_pcie_ib` carry mapping capabilities; `struct iproc_pcie` is the central state block used by all iProc source files.
- Integration role: this is the contract between glue drivers (`pcie-iproc-platform.c`, `pcie-iproc-bcma.c`), the common core (`pcie-iproc.c`), and MSI support (`pcie-iproc-msi.c`). It also provides compile-time stubs when `CONFIG_PCIE_IPROC_MSI` is disabled.
- Study notes: the comments explain the architectural difference between PAXB (external endpoint RC wrapper) and PAXC (internal emulated endpoint RC wrapper), which drives many conditionals in the implementation.
- Risks: `struct iproc_pcie` exposes many behavior booleans instead of a single capability object, so correct initialization order matters. MSI APIs are optional behind `CONFIG_PCIE_IPROC_MSI`, so callers must tolerate `-ENODEV`.
