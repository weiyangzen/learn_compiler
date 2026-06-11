# Research: sources/bpf-next/drivers/mailbox/hi6220-mailbox.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/hi6220-mailbox.c`
- Purpose and key symbols: Hi6220 mailbox with 32 slots, fixed 8-word messages, interrupt-driven RX/TX-ack, and per-channel metadata in `struct hi6220_mbox_chan` including slot, destination IRQ, and acknowledge IRQ.
- Dependencies and integration: uses two MMIO regions (`ipc` and mailbox data area), one shared IRQ, and DT phandle args `(channel, dst_irq, ack_irq)`. `hi6220_mbox_send_data()` writes the payload into the slot and raises a destination interrupt; the IRQ handler demultiplexes `ack_irq` vectors via `irq_map_chan`.
- Risks and study notes: channel ownership is keyed by `ack_irq`, and `hi6220_mbox_xlate()`’s “in use” check looks suspicious because it compares equality rather than non-NULL occupancy. TX can run in IRQ or polling mode depending on `hi6220,mbox-tx-noirq`, so both paths are relevant for review.
