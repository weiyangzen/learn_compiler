# Research: sources/bpf-next/drivers/mailbox/exynos-mailbox.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/exynos-mailbox.c`
- Purpose and key symbols: minimal Samsung/Google Exynos doorbell mailbox. It only exposes virtual channels that all map to hardware interrupt-generation bits in `EXYNOS_MBOX_INTGR1`; actual target channel ID is carried in `struct exynos_mbox_msg`.
- Dependencies and integration: depends on `linux/mailbox/exynos-message.h` for the user-visible message format, enables the `pclk`, masks all incoming interrupts, and registers polling-only channels via `exynos_mbox_of_xlate()` by returning the first free logical channel.
- Risks and study notes: this is transmit-only in practice from the visible code; there is no receive ISR or ack path. Logical mailbox channels are software handles only, so resource management is simple but consumers must pass a valid `chan_id` in the payload, not rely on the mailbox channel object itself.
