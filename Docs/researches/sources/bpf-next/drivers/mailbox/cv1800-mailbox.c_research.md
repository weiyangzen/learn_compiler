# Research: sources/bpf-next/drivers/mailbox/cv1800-mailbox.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/cv1800-mailbox.c`
- Purpose and key symbols: Sophgo CV1800 mailbox with 8 channels, fixed 8-byte messages, and one context slot per channel in MMIO (`MAILBOX_CONTEXT_OFFSET/SIZE`). `cv1800_mbox_chan_priv` stores channel index and target CPU.
- Dependencies and integration: DT xlate sets `(channel, cpu)` dynamically per use; send writes directly into the context area and toggles set/enable bits, while RX uses a hard IRQ to mark pending channels and a threaded IRQ to copy the 8-byte payload and notify clients.
- Risks and study notes: `content[]` is a transient per-channel pointer set in hard IRQ and consumed in thread context, so overlapping interrupts on the same channel are the key concurrency path. The code assumes one fixed receive CPU (`RECV_CPU = 1`) and does not validate `spec->args_count` visibly in xlate.
