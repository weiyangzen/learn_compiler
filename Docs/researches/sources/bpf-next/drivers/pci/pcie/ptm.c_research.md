# Research: sources/bpf-next/drivers/pci/pcie/ptm.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/ptm.c`
- PCIe Precision Time Measurement support: discovers PTM capabilities, persists PTM control state across suspend, recursively enables/disables PTM along the upstream path, and optionally exposes PTM context hooks through debugfs.
- Key symbols: `pci_ptm_init()`, `pci_enable_ptm()`, `pci_disable_ptm()`, `pci_suspend_ptm()/pci_resume_ptm()`, plus debugfs helpers `pcie_ptm_create_debugfs()` / `pcie_ptm_destroy_debugfs()`.
- Dependencies: relies on PTM extended capability fields, upstream PTM-capable bridge discovery via `pci_upstream_ptm()`, atomic reference counting in `dev->ptm_enable_cnt`, and caller-provided `struct pcie_ptm_ops` for debugfs.
- Risk/study notes: PTM enablement is path-dependent, not local; a non-root device cannot enable PTM unless every upstream hop needed for PTM message routing is already PTM-capable and enabled.
