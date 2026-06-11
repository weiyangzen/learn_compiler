# Research: sources/bpf-next/drivers/scsi/mvsas/mv_init.c

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mvsas/mv_init.c`
- Purpose: common PCI/lifecycle layer for the `mvsas` driver, wiring libsas transport callbacks to chip-family dispatch implementations and managing host allocation, DMA memory, IRQs, and sysfs attributes.
- Important symbols: `mvs_chips[]` selects family capabilities and dispatch tables; `mvs_transport_ops` binds libsas callbacks; `mvs_alloc()/mvs_free()` manage DMA rings, slots, bulk buffers, and pools; `mvs_pci_init()/mvs_pci_remove()` implement PCI probe/remove; `interrupt_coalescing` is a module-global tunable exposed via sysfs.
- Dependencies: PCI, libsas (`sas_domain_attach_transport`, `sas_register_ha`), shared `mv_sas.h` types, and family dispatch tables from `mv_64xx.c` / `mv_94xx.c`.
- Integration role: this is the top-level driver entry point and the glue between generic libsas behavior and Marvell-family MMIO back ends.
- Risks: the probe error paths do not fully unwind partially created `mvi`/`shost` state before `pci_release_regions()`/`pci_disable_device()`, so failure after some allocations may leak memory. `interrupt_coalescing_store()` uses `sscanf()` on the sysfs buffer and returns `strlen(buffer)` instead of the provided `size`, which is not ideal for sysfs semantics.
- Study notes: the architecture is layered cleanly: PCI probe picks a `mvs_chip_info`, allocates one or more `mvs_info` cores, calls the family `chip_init`, then registers a single libsas host with per-core PHY/port arrays.
