# Research: sources/bpf-next/drivers/ata/sata_sil24.c

Source group: `group-001051-8b87ff9c4e9b`
Grouped report: `Docs/researches/groups/group-001051-8b87ff9c4e9b_research.md`

## `sources/bpf-next/drivers/ata/sata_sil24.c`
Purpose: newer Silicon Image SATA-2 driver for `3124/3132/3131` class controllers with NCQ and port-multiplier support. Important symbols/config: PRB/SGE command formats (`struct sil24_prb`, `struct sil24_sge`), `union sil24_cmd_block`, `sil24_cerr_db[]` error decoding, `sil24_port_priv` with `do_port_rst`, MSI module parameter `msi`, and port-count encoding via `SIL24_NPORTS2FLAG()`. Dependencies/integration: inherits from `sata_pmp_port_ops`, uses coherent PAGE-sized per-command blocks, 64-bit DMA, PCI host/port BARs, and libata PMP/NCQ infrastructure. Risks: controller LRAM read-corruption erratum forces exclusive execution in `sil24_qc_defer()`, PCI-X IRQ write-one-clear mode knowingly permits spurious interrupts, several fatal conditions force port reset retry logic, and build/link correctness depends on `sizeof(union sil24_cmd_block) == PAGE_SIZE`. Study notes: internal polled commands reuse command block 0 via `sil24_exec_polled_cmd()`, and PMP attach has a visible Marvell `mv4140` quirk that disables NCQ.
