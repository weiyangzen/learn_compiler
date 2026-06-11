# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-irq.c

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-irq.c`
- Purpose: top-level IRQ handler for mailbox/software and hardware interrupt sources.
- Important flow: `cx18_irq_handler()` reads SW1/SW2/HW2 status masked by cached enables, acknowledges each source, dispatches SW1 mailbox commands via `epu_cmd()`, and wakes mailbox waiters on SW2 ack interrupts via `xpu_ack()`.
- Dependencies/integration: uses register helpers, mailbox command processing, and IRQ bit definitions; this is the bridge from device interrupts to deferred mailbox work and synchronous API callers.
- Risks/study notes: ordering matters, and the code explicitly handles SW1 first because firmware times out incoming mailboxes quickly; HW2 I2C interrupt handling is noted but unimplemented.
