# Research: sources/bpf-next/drivers/ata/pata_octeon_cf.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_octeon_cf.c`
Octeon-specific libata platform driver for bootbus-connected CompactFlash, supporting 8-bit PIO, 16-bit PIO, and 16-bit True IDE with optional DMA via module param `enable_dma`. Key symbols are `struct octeon_cf_port`, bootbus timing helpers (`ns_to_tim_reg()`, `octeon_cf_set_piomode()`, `octeon_cf_set_dmamode()`), custom 8/16-bit taskfile and data paths, DMA completion via `octeon_cf_interrupt()` plus `octeon_cf_delayed_finish()`, and DT parsing in `octeon_cf_probe()` (`cavium,true-ide`, `cavium,bus-width`, `cavium,dma-engine-handle`). It depends on Octeon CSR accessors, OF/platform resources, hrtimers, and libata SFF/BMDMA state handling; integration is a `platform_driver` bound to `cavium,ebt3000-compact-flash`. Main risks/study notes: `octeon_cf_ops` is a mutable static that is rewritten per probe, which is unsafe if multiple instances need different callbacks; DMA completion is partly IRQ-driven and partly busy-poll/timer-driven; the 16-bit PIO helpers use raw casts and board-specific register packing assumptions.
