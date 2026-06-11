# Research: sources/bpf-next/drivers/soc/aspeed/aspeed-lpc-snoop.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/aspeed/aspeed-lpc-snoop.c`
- Purpose: misc-device driver exposing one or two LPC snoop channels that capture host writes to selected LPC I/O ports into FIFOs.
- Important symbols: `struct aspeed_lpc_snoop_channel`, `channel_cfgs[]`, IRQ handler `aspeed_lpc_snoop_irq()`, user read/poll file ops, and `aspeed_lpc_enable_snoop()`.
- Dependencies/config: syscon regmap from parent LPC node, shared IRQ, clock, DT property `snoop-ports`, miscdevice per enabled channel.
- Integration role: passive host-observation facility, commonly for POST code capture.
- Risks: on FIFO overflow the oldest byte is discarded; channel teardown notes a concurrent-reader safety caveat; probe succeeds if at least one channel is configured.
- Study notes: AST2400 vs AST2500/2600 differences are data-driven via `has_hicrb_ensnp`.
