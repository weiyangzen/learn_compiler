# Research: sources/bpf-next/drivers/scsi/aacraid/nark.c

Source group: `group-003171-4af219f359d2`
Grouped report: `Docs/researches/groups/group-003171-4af219f359d2_research.md`

## `sources/bpf-next/drivers/scsi/aacraid/nark.c`
- Purpose: hardware shim for NEMER/ARK split-BAR adapters.
- Important symbols: `aac_nark_ioremap()` and `aac_nark_init()`.
- Dependencies: `struct rx_registers`, BAR layout assumptions from PCI config space, RX communication selection via `aac_rx_select_comm()`, and common RX initialization via `_aac_rx_init()`.
- Integration role: provides only the hardware-specific mapping strategy, then reuses the RX-family transport/initialization stack unchanged.
- Risks: mapping assumes BAR0/BAR1 form a 64-bit register window and BAR2 is the main memory window; unmap order is manual and split across `dev->regs.rx` and `dev->base`.
- Study notes: this file is intentionally thin; it is best read as a board-specific adapter-op override layer on top of `rx.c`.
