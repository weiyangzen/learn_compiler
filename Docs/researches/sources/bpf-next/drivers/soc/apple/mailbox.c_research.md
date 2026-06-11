# Research: sources/bpf-next/drivers/soc/apple/mailbox.c

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/apple/mailbox.c`
- Purpose: MMIO mailbox driver for Apple ASC and M3 variants, providing a 96-bit message channel between the application CPU and co-processors.
- Important symbols: `struct apple_mbox_hw` abstracts register layouts; exported API `apple_mbox_get*()`, `apple_mbox_start/stop()`, `apple_mbox_send()`, `apple_mbox_poll()`; IRQ handlers split send-empty and receive-not-empty paths.
- Dependencies/config: platform/of device, runtime PM, IRQs by name, device links for consumers, and callbacks installed by higher layers like RTKit.
- Integration role: low-level transport used by `rtkit.c` and likely other Apple coprocessor drivers.
- Risks: `apple_mbox_send()` waits by enabling the send-empty IRQ dynamically, so misuse without `apple_mbox_start()` will fail indirectly; mailbox-level IRQ ack semantics differ by hardware and are easy to misread.
- Study notes: the driver treats mailbox FIFO state plus main interrupt-controller state together; the comments explain why level-triggered interrupts require explicit mailbox acks on some paths.
