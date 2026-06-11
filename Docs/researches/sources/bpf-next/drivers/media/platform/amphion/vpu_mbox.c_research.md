# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_mbox.c

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_mbox.c`
- Purpose: mailbox transport wrapper for core TX/RX channels and IRQ ingress.
- Important symbols/config: per-core channels `tx0`, `tx1`, `rx`; `vpu_mbox_rx_callback()` forwards IRQ values to `vpu_isr()`; `vpu_mbox_send_type()` and `vpu_mbox_send_msg()` implement the two-step signaling pattern.
- Dependencies/integration: used by core runtime PM and command/message transport.
- Risks/study notes: channel allocation is name-based and all-or-nothing; `tx_type` is blocking while `tx_data` is async, so ordering relies on mailbox framework behavior and explicit command-buffer barriers elsewhere.
