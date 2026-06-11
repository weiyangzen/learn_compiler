# Research: sources/bpf-next/drivers/media/pci/mantis/mantis_common.h

Source group: `group-002169-b8328672e4ab`
Grouped report: `Docs/researches/groups/group-002169-b8328672e4ab_research.md`

## `sources/bpf-next/drivers/media/pci/mantis/mantis_common.h`
- **Purpose/integration:** Shared core definitions for the Mantis stack: logging macro `dprintk`, MMIO helpers `mmread/mmwrite`, subsystem/vendor IDs, `MAKE_ENTRY()` for PCI ID table rows, and the main state containers `mantis_hwconfig`, `mantis_pci_drvdata`, and `mantis_pci`.
- **Risks/study notes:** `dprintk` assumes a local variable named `mantis`, so call sites are context-sensitive. `MAKE_ENTRY()` stores a pointer to a compound-literal `mantis_pci_drvdata`; at file-scope use this has static lifetime, but it is a subtle pattern. `mantis_mask_ints()`/`mantis_unmask_ints()` are the shared locking boundary for interrupt-mask register access.
