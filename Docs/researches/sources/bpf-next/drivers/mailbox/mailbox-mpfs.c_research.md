# Research: sources/bpf-next/drivers/mailbox/mailbox-mpfs.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/mailbox-mpfs.c`
- Purpose and key symbols: Microchip PolarFire SoC system-controller mailbox driver with one channel, used for service requests through SCB control/status registers and a mailbox SRAM window. It supports both newer syscon/regmap-based bindings and an older multi-resource format.
- Dependencies and integration: plugs into the mailbox framework with polling for TX completion and IRQ-driven RX; callers pass `struct mpfs_mss_msg`, and responses are filled into `struct mpfs_mss_response`. Probe can use either syscon lookups (`control_scb`, `sysreg_scb`) or raw MMIO.
- Risks and study notes: response handling is stateful at controller scope (`mbox->response`, `resp_offset`), so concurrent use of the single channel is the main correctness boundary. The busy/status checks are split between interrupt completion and polled `last_tx_done()`, and failed services are explicitly expected to surface there rather than by IRQ.
