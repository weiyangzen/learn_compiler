# Research: sources/bpf-next/drivers/pci/Makefile

Source group: `group-002945-36ecce55c0bb`
Grouped report: `Docs/researches/groups/group-002945-36ecce55c0bb_research.md`

## `sources/bpf-next/drivers/pci/Makefile`
- Purpose: build map for the PCI core and optional subcomponents.
- Important contents: `CONFIG_PCI` builds the main core objects (`access.o`, `bus.o`, `probe.o`, `pci.o`, `setup-bus.o`, etc.) and recurses into `msi/`, `pcie/`, and `pwrctrl/`.
- Dependencies/integration: optional objects track Kconfig directly, e.g. `quirks.o` on `CONFIG_PCI_QUIRKS`, `ats.o` on `CONFIG_PCI_ATS`, `iov.o` on `CONFIG_PCI_IOV`, `doe.o`/`ide.o`/`tsm.o`, controller subdirs, and tracing via `trace.o`.
- Risks/study notes: this file shows feature-to-object ownership. `subdir-ccflags-$(CONFIG_PCI_DEBUG) := -DDEBUG` means debug logging is compile-time enabled across the PCI directory, not per-file.
