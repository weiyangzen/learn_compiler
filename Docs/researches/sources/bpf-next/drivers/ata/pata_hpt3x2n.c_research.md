# Research: sources/bpf-next/drivers/ata/pata_hpt3x2n.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_hpt3x2n.c`
Driver for newer HighPoint 371N/372N/302N controllers, structurally similar to `pata_hpt37x` but centered on a fixed 66 MHz DPLL timing table and runtime clock-source switching between PCI and PLL.

- Important symbols: `hpt3x2n_clocks[]` includes UDMA7..PIO0 timings; `hpt3x2n_set_mode()` writes timing subsets into per-device PCI config registers; `hpt372n_filter()` blocks lower UDMA and MWDMA for Marvell-bridged SATA devices.
- Clock control: `hpt3x2n_set_clock()` manipulates BAR4 MMIO registers (`0x70`..`0x7b`) to tristate buses, switch source (`0x21` PLL or `0x23` PCI), and reset channels; `hpt3x2n_use_dpll()` requires DPLL for writes and 66 MHz PCI; `hpt3x2n_qc_defer()` serializes cross-port access when a clock-source flip would conflict with an active peer port.
- Probe/init: `hpt3x2n_init_one()` identifies N-series devices via revision gates, calibrates DPLL through `0x5b/0x5c`, sets `host->private_data` to bitflags (`PCI66`, `USE_DPLL`), and hands off to `ata_pci_bmdma_init_one()`.
- Integration role: custom `qc_issue`/`qc_defer` is the main architectural difference versus simpler libata PCI drivers; transfer scheduling depends on controller-global clock state, not only per-port state.
- Risks/study notes: `private_data` is used as an integer flag container cast through `void *`; timing table is hard-coded to 66 MHz DPLL; comments note PLL policy is unfinished.
