# Research: sources/bpf-next/drivers/mailbox/mailbox-altera.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/mailbox-altera.c`
- Purpose and key symbols: Altera mailbox with exactly one channel, auto-detecting sender vs receiver by probing whether `MAILBOX_PTR_REG` is writable. Data format is just two 32-bit words (`CMD`, `PTR`).
- Dependencies and integration: integrates with the mailbox framework in IRQ or polling mode depending on whether an IRQ resource exists and whether the instance is sender or receiver. Receiver fallback uses a periodic timer to poll `STS_PENDING`.
- Risks and study notes: sender/receiver role detection is hardware-probing rather than DT-described, so bring-up issues will likely start there. RX callbacks receive a stack `u32 data[2]`; as with similar drivers, client code must not retain the pointer past the callback.
