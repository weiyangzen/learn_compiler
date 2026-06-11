# Research: sources/bpf-next/drivers/mailbox/stm32-ipcc.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/stm32-ipcc.c`
- Purpose: STM32 inter-processor communication controller exposing one mailbox channel per hardware IPCC lane, with separate RX and TX IRQ lines and per-processor register views.
- Important symbols/config: proc-local registers are at `reg_base + proc_id * IPCC_PROC_OFFST`; channel count comes from `IPCC_HWCFGR`; RX occupancy bits are low 16 bits and TX-free bits are high 16 bits in the same mask register.
- Core flow: startup enables the clock and unmasks RX occupancy interrupts for the channel; send marks the TX channel occupied in `XSCR` and unmasks the corresponding TX-free interrupt; RX IRQ scans unmasked occupied channels from the remote processor view, calls `mbox_chan_received_data(NULL)`, and acknowledges via `XSCR`; TX IRQ scans unmasked free channels, masks them again, and calls `mbox_chan_txdone()`.
- Dependencies/integration: DT requires `st,proc-id`, named IRQs `rx` and `tx`, and optional `wakeup-source`; probe enables the clock, initializes masks/interrupt enables, registers both threaded IRQs, and then registers a TX-done-IRQ mailbox controller.
- Risks/study notes: payload-less design means clients communicate out-of-band; suspend/resume only save/restore `XMR` and `XCR`; clock is enabled at probe for discovery then disabled, and later reference-counted per channel startup/shutdown.
