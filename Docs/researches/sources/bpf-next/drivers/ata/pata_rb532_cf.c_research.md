# Research: sources/bpf-next/drivers/ata/pata_rb532_cf.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_rb532_cf.c`
Platform/libata driver for the RouterBOARD 532 CompactFlash interface. Important symbols are `struct rb532_cf_info`, the GPIO-assisted IRQ wrapper `rb532_pata_irq_handler()`, fixed register offsets like `RB500_CF_REG_DBUF32`, and `rb532_pata_setup_ports()` which overlays custom address offsets onto standard libata SFF register setup. It depends on platform MMIO, a GPIO line used to sense interrupt polarity, libata SFF with 32-bit data transfers, and RouterBoard-specific headers. Risks/study notes: IRQ handling toggles trigger type inside the handler based on GPIO state, which is highly board-specific; the mapping is hard-coded for one port and one register layout.
