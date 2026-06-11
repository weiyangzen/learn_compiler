# Research: sources/bpf-next/drivers/mailbox/bcm2835-mailbox.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/bcm2835-mailbox.c`
- Purpose and key symbols: classic BCM2835 ARM<->VideoCore mailbox, single channel, 32-bit messages only. TX uses mailbox 1 (`MAIL1_WRT`), RX drains mailbox 0 (`MAIL0_RD`) until empty.
- Dependencies and integration: standard mailbox controller with polling for TX completion (`MAIL1_STA & ARM_MS_FULL`) and IRQ-driven RX. DT xlate always returns the sole channel and rejects any phandle args.
- Risks and study notes: there is no hardware-side framing beyond a single 32-bit word, so higher-level protocols must own encoding/ordering. The driver intentionally relies on the hardware’s FIFO behavior and a spinlock only around TX register writes/status reads.
