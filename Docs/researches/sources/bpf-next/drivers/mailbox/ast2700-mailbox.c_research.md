# Research: sources/bpf-next/drivers/mailbox/ast2700-mailbox.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/ast2700-mailbox.c`
- Purpose and key symbols: ASPEED AST2700 IPC mailbox exposing 4 channels of fixed-size messages (`msg_size = 0x20`). Registers are minimal: trigger, enable, status, and per-channel data windows (`IPCR_*`).
- Dependencies and integration: each mailbox channel allocates a private RX buffer in `con_priv`; TX is polled (`last_tx_done` checks `IPCR_STATUS`), RX is interrupt-driven, and startup/shutdown only toggle the channel bit in `IPCR_ENABLE` under a spinlock.
- Risks and study notes: `ast2700_mbox_irq()` masks received channels by `RX_IRQ_MASK` (`0xf`), which matches the current 4-channel data but would silently truncate wider hardware; `con_priv` doubles as RX storage, so users must treat callback data as transient channel-owned memory.
