# Research: sources/bpf-next/drivers/ata/pata_icside.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_icside.c`
ARM/Acorn expansion-card PATA driver for ICS IDE hardware, supporting distinct “v5” and “v6” PCB layouts plus custom DMA through the RiscPC IOMD DMA engine rather than PCI-style BMDMA.

- Important symbols: `struct pata_icside_state` tracks IRQ ports, IOC base, controller type, DMA channel, per-port routing and cached DMA cycle speeds; `struct pata_icside_info` is a probe-time assembly object describing mapped resources and port layouts.
- IRQ/config variants: `pata_icside_ops_arcin_v5` and `_v6` implement board-specific interrupt enable/disable/pending operations; `pata_icside_register_v5()`/`_v6()` map different resources and populate per-port `portinfo`.
- DMA path: `pata_icside_set_dmamode()` converts ATA timing requirements into one of four IOMD DMA timing types A-D; `pata_icside_bmdma_setup/start/stop/status()` adapt libata BMDMA hooks to the shared IOMD DMA channel and board-specific interrupt status bits.
- Integration role: expansion-card probe reads four ID bits from `ICS_IDENT_OFFSET`, selects board generation, optionally enables EASI access, then allocates a simplex `ata_host` and per-port register windows with `pata_icside_setup_ioaddr()`.
- Risks/study notes: driver relies on shared IRQ/simplex assumptions rather than enforcing mutual exclusion itself; `postreset` can permanently mark empty ports disabled to suppress floating-interrupt noise on v6 boards.
