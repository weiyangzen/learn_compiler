# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-main.c

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-main.c`
- Purpose: PCI driver entrypoint for `ddbridge`.
- Important symbols: `msi` module param; `ddb_probe()`; `ddb_remove()`; IRQ/MSI helpers `ddb_irq_init()`, `ddb_irq_disable()`, `ddb_msi_exit()`, `ddb_irq_exit()`; PCI ID table `ddb_id_table`.
- Probe flow: enable PCI, set DMA mask, allocate `struct ddb`, resolve board info via `get_ddb_info()`, map BAR0, read `hwid/regmapid`, zero DMA bases, initialize IRQs, then hand off to `ddb_init()`.
- Integration: this file is the shell around the deeper core in `ddbridge-core.c`; it only knows enough to bring hardware online and tear it down.
- Risks/study notes: cleanup is layered but manual. MSI path can request either 1 or 2 vectors and changes interrupt masks accordingly, so debugging interrupt issues requires checking both `ddb_irq_init()` and the split handlers in core.
