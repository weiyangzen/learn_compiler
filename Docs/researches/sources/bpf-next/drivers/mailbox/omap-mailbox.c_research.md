# Research: sources/bpf-next/drivers/mailbox/omap-mailbox.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/omap-mailbox.c`
- Purpose: TI/Nokia OMAP/K3 mailbox controller supporting multiple FIFO pairs defined by DT child nodes, with per-channel TX/RX FIFO routing and shared interrupt registers.
- Important symbols/config: `omap_mbox_fifo` precomputes message/fifo/IRQ register offsets and interrupt bits; `omap_mbox_match_data` selects OMAP2-style or OMAP4-style IRQ register layout and whether the mailbox is exclusive for suspend checks; child nodes provide `ti,mbox-tx`, `ti,mbox-rx`, and optional `ti,mbox-send-noirq`.
- Core flow: startup requests a shared threaded IRQ, optionally switches the framework channel to ACK mode for `send_no_irq`, and enables RX IRQs; send path either writes normally and waits for TX-ready IRQs, or uses the `send_no_irq` special case that self-acks RX state inline; IRQ thread drains RX FIFO and/or handles TX-ready by calling `mbox_chan_txdone()`.
- Dependencies/integration: runtime PM gates controller access; OF translation uses a phandle argument that points to a child mailbox node name rather than a numeric index; controller advertises `txdone_irq=true` even though the hardware signal is effectively “TX FIFO not full.”
- Risks/study notes: DT child parsing fully defines channel topology, so misdescribed FIFO/user IDs break register mapping; suspend refuses to proceed on exclusive mailbox variants if unread RX messages remain; `send_no_irq` directly manipulates RX-side state and is clearly a hardware-specific workaround path.
