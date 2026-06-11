# Research: sources/bpf-next/drivers/mailbox/platform_mhu.c

Source group: `group-002072-dfba54666b07`
Grouped report: `Docs/researches/groups/group-002072-dfba54666b07_research.md`

## `sources/bpf-next/drivers/mailbox/platform_mhu.c`
- Purpose: platform mailbox controller for a 3-channel MHU-style block with separate RX and TX register windows per security/low-power/high-priority lane.
- Important symbols/config: each `platform_mhu_link` stores one IRQ and paired `tx_reg`/`rx_reg`; channels map to offsets `MHU_SEC_OFFSET`, `MHU_LP_OFFSET`, and `MHU_HP_OFFSET`, with TX windows at `+TX_REG_OFFSET`.
- Core flow: RX IRQ reads `INTR_STAT`, passes the raw 32-bit value upward via `mbox_chan_received_data()`, then clears the same bits; TX send writes the caller’s 32-bit value to `INTR_SET`; `last_tx_done` polls for zero in TX `INTR_STAT`.
- Dependencies/integration: startup clears any pending TX status and requests a shared IRQ per channel; controller uses polling for TX completion.
- Risks/study notes: payload type is just a bitmask pointer to stack/local caller data; the controller exposes exactly three channels and assumes matching IRQ resources exist for all.
