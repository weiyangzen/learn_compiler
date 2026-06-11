# Research: sources/bpf-next/include/linux/mailbox_controller.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/mailbox_controller.h`
Defines the mailbox controller/provider side: `MBOX_NO_MSG`, txdone mode bits, `struct mbox_chan_ops`, `struct mbox_controller`, queue length constant `MBOX_TX_QUEUE_LEN`, and the runtime channel object `struct mbox_chan`. It establishes the split between controller hardware methods (`send_data`, `flush`, `startup`, `shutdown`, `last_tx_done`, `peek_data`) and framework-owned state such as queued messages, `active_req`, completion, and polling timer fields.
Dependencies include timers, completion, OF, spinlocks, and generic device types. Integration role is central: all mailbox drivers register a controller here, and all mailbox clients ultimately operate against `struct mbox_chan`; risks are mostly around atomic-context requirements, IRQ-vs-poll txdone selection, and respecting the framework queueing model rather than managing parallel state out of band.
