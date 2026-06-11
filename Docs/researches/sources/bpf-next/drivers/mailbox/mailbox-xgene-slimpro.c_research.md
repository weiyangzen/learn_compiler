# Research: sources/bpf-next/drivers/mailbox/mailbox-xgene-slimpro.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/mailbox-xgene-slimpro.c`
- Purpose: APM X-Gene SlimPRO mailbox controller with up to 8 independent doorbell-style channels, each with its own IRQ.
- Important symbols/config: each `slimpro_mbox_chan` has channel-local register base, IRQ, and a 3-word RX buffer; `REG_DB_*` registers model IN/OUT payload words and status/mask bits for ACK and message-available.
- Core flow: `send_data` writes 3 words to `DOUT0/DOUT1/OUT`; IRQ handler checks ACK status first and calls `mbox_chan_txdone()`, then checks message-available, reads 3 words into `rx_msg`, clears status, and calls `mbox_chan_received_data()`.
- Dependencies/integration: probe ioremaps one register block and slices it into `MBOX_REG_SET_OFFSET` windows per channel; works with both OF and ACPI (`APMC0D01`); controller uses framework TX-done IRQ mode.
- Risks/study notes: startup uses `devm_request_irq()` per channel and shutdown uses `devm_free_irq()`; controller channel count equals the number of successfully discovered IRQs, so missing later IRQs truncate exposed channels.
