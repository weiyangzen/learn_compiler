# Research: sources/bpf-next/drivers/mailbox/armada-37xx-rwtm-mailbox.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/armada-37xx-rwtm-mailbox.c`
- Purpose and key symbols: very small single-channel mailbox for Armada 37xx rWTM BIU. Register interface is command/16-argument TX (`RWTM_MBOX_PARAM(i)`, `RWTM_MBOX_COMMAND`) plus return/status RX (`RWTM_MBOX_RETURN_STATUS`, `RWTM_MBOX_STATUS(i)`), wrapped in `struct a37xx_mbox`.
- Dependencies and integration: uses the generic mailbox framework with one channel only; `a37xx_mbox_send_data()` writes `struct armada_37xx_rwtm_tx_msg`, `a37xx_mbox_receive()` fills `struct armada_37xx_rwtm_rx_msg`, and startup/shutdown requests/frees the single IRQ and unmasks `SP_CMD_COMPLETE` / queue-full conditions.
- Risks and study notes: readiness is only warned on, not enforced, so callers can push while firmware is “not ready”; queue-full detection uses FIFO counters but there is no explicit tx polling path; because startup does `devm_request_irq()` per channel activation, lifetime assumptions are simple but worth checking against repeated startup/shutdown sequences.
