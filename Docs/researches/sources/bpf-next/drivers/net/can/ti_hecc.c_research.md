# Research: sources/bpf-next/drivers/net/can/ti_hecc.c

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/ti_hecc.c`
- Purpose: platform driver for TI HECC CAN controllers, using hardware mailboxes for TX and RX plus CAN RX offload ordered by mailbox timestamps.
- Important symbols/config: mailbox sizing macros (`HECC_MAX_TX_MBOX`, `HECC_MAX_RX_MBOX`); register helpers `hecc_*`; reset/start/stop in `ti_hecc_reset/start/stop`; TX mailbox scheduler in `ti_hecc_xmit()`; RX offload reader `ti_hecc_mailbox_read()`; IRQ handler `ti_hecc_interrupt()`.
- Dependencies/integration: uses Linux CAN core, CAN RX offload timestamp mode, platform named MMIO resources (`hecc`, `hecc-ram`, `mbx`), optional transceiver regulator, OF property `ti,use-hecc1int`, and clock control.
- Risks/study notes: TX logic depends on mailbox-count power-of-two math and priority rollover semantics; RX overflow handling relies on overwrite protection except for the last RX mailbox; suspend/resume only toggles power-down/clock and does not visibly rebuild mailbox configuration.
