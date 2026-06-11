# Research: sources/bpf-next/drivers/mailbox/hi3660-mailbox.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/hi3660-mailbox.c`
- Purpose and key symbols: HiSilicon Hi3660 mailbox controller with 32 channels, each using a per-channel register block plus a global IPC lock register. TX messages are fixed 8 words and use explicit channel acquisition/unlock sequences before sending.
- Dependencies and integration: DT xlate assigns `(channel, dst_irq, ack_irq)` into `struct hi3660_chan_info`; mailbox startup unlocks the IPC and acquires the channel, while send waits for `READY/ACK` state transitions and then writes destination, mode, data, and send trigger.
- Risks and study notes: there is no receive-side interrupt handler in this file, so the visible implementation is essentially a controlled TX path only. The channel number is stored in `con_priv` via integer-to-pointer casts, which is common in kernel code but a detail to watch when tracing types.
