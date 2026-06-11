# Research: sources/bpf-next/drivers/dma/ioat/init.c

Source group: `group-001265-0525592bbc84`
Grouped report: `Docs/researches/groups/group-001265-0525592bbc84_research.md`

## `sources/bpf-next/drivers/dma/ioat/init.c`
- Purpose: module/bootstrap layer for I/OAT: PCI ID matching, capability detection, self-tests, interrupt selection, channel enumeration, dmaengine registration, and PCIe error/shutdown handling.
- Important symbols/configuration: `ioat_pci_tbl`; module params `ioat_dca_enabled`, `ioat_pending_level`, `ioat_interrupt_style`; probe stack `ioat_pci_probe` -> `ioat3_dma_probe` -> `ioat_probe`; self-tests `ioat_dma_self_test` and `ioat_xor_val_self_test`.
- Dependencies/integration/risk/study notes: depends on PCI, DCA, dmaengine registration, and helpers from `dma.c`/`prep.c`/`sysfs.c`; integrates hardware capability bits into dmaengine ops and allocates SED pools for RAID16; risks are strong model-specific branching, interrupt fallback complexity, and self-test gating that can disable the device during probe.
