# Research: sources/bpf-next/drivers/mailbox/arm_mhu.c

Source group: `group-002070-10deedb36752`
Grouped report: `Docs/researches/groups/group-002070-10deedb36752_research.md`

## `sources/bpf-next/drivers/mailbox/arm_mhu.c`
- Purpose: classic ARM MHU AMBA mailbox controller driver with three fixed physical channels.
- Key symbols: register offsets `INTR_STAT_OFS/SET/CLR`, `MHU_LP/HP/SEC_OFFSET`, `struct arm_mhu`, `mhu_rx_interrupt()`, `mhu_send_data()`, `mhu_startup()/shutdown()`.
- Dependencies/integration: AMBA bus, OF compatibility `"arm,mhu"`, Linux mailbox controller API. Exposes 3 `mbox_chan`s directly with raw `u32` payloads.
- Risks: TX completion is polling-based (`txdone_poll = true`) and `last_tx_done()` just checks the TX status register. IRQ is requested on channel startup rather than probe, so client open/close affects IRQ lifetime.
