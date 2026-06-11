# Research: sources/bpf-next/drivers/mailbox/sprd-mailbox.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/sprd-mailbox.c`
- Purpose: Unisoc/Spreadtrum mailbox controller using a dedicated inbox for TX and one or two outboxes for RX, with revision-specific channel count and FIFO status handling.
- Important symbols/config: `sprd_mbox_info` selects revision R1/R2 and optional supplementary outbox ID; TX messages are always two 32-bit words plus a target ID; outbox FIFO depth is discovered from hardware; R1 exposes 8 channels, R2 exposes 16.
- Core flow: `send_data` writes two words to inbox message registers, writes the channel ID, and triggers TX; inbox ISR examines delivery/busy bits to determine when remote fetch completed and calls `mbox_chan_txdone()`; outbox ISR drains queued messages, looks up `priv->chan[id]`, and forwards the two-word array through `mbox_chan_received_data()`.
- Dependencies/integration: startup reference-counts users and globally enables/disables inbox/outbox interrupts on first open/last close; optional supplementary outbox IRQ maps to another outbox base at `supp_id * 0x1000`; controller uses TX-done IRQ mode and also implements `flush()` by polling busy bits.
- Risks/study notes: outbox receive path drops messages if no client is bound to the addressed channel; startup/shutdown are global side-effecting operations across all channels, not per-channel masks; R2 uses different overflow/delivery register semantics than R1.
