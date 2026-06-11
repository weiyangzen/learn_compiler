# Research: sources/bpf-next/drivers/mailbox/mailbox-th1520.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/mailbox-th1520.c`
- Purpose: T-Head TH1520 inter-CPU mailbox controller for four CPU endpoints with 28-byte payloads plus an ACK word.
- Important symbols/config: per-channel `th1520_mbox_con_priv` tracks local/remote MMIO windows and target CPU index; `TH_1520_MBOX_INFO0..INFO6` carry payload, `INFO7` carries ACK magic `0xdeadbeaf`; `TH_1520_MBOX_GEN_RX_DATA` and `TH_1520_MBOX_GEN_TX_ACK` trigger remote interrupts.
- Core flow: `send_data` writes payload to remote INFO registers and sets remote GEN RX bit; shared IRQ handler reads the current CPU status register, clears channel status, handles either inbound payload (`INFO0 != 0`) or inbound ACK (`INFO7 == ACK_MAGIC`), then calls `mbox_chan_received_data()` or `mbox_chan_txdone()`.
- Dependencies/integration: clocks are bulk-enabled at probe and managed across runtime/system PM; DT resources must provide one `local` and three `remote-icu*` windows, with `remote-icu0` requiring a hardcoded `0x4000` offset quirk; controller uses mailbox TX-done IRQ mode.
- Risks/study notes: `.startup()` requests the shared IRQ per channel and `.shutdown()` frees it manually; comments justify mixing devm-managed controller lifetime with manual shared IRQ handling; channel 0 is rejected in `xlate()` because it would target the local CPU itself.
