# Research: sources/bpf-next/drivers/ata/pata_ninja32.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_ninja32.c`
Driver for Ninja32 CardBus PATA hardware with a custom BAR0 layout and very limited timing control.

- Important symbols: `ninja32_set_piomode()` writes one byte to `bmdma_addr + 0x1f`; `ninja32_dev_select()` forces a safe timing before device select, then restores the chosen device’s PIO timing.
- Probe/init: `ninja32_init_one()` maps BAR0, wires taskfile/ctl/BMDMA windows from fixed offsets, marks `ATA_PFLAG_PIO32|PIO32CHANGE`, programs chipset defaults with `ninja32_program()`, and activates with standard BMDMA IRQ handling.
- Integration role: despite using `ata_bmdma_port_ops`, the file explicitly treats the controller as non-generic SFF with vendor-specific register layout.
- Risks/study notes: comments note shared PIO/DMA timings but the file only implements PIO programming; various programmed register values are tagged “Unknown”, so knowledge is partly empirical.
