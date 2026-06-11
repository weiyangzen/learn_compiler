# Research: sources/bpf-next/drivers/mfd/mt6397-irq.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/mt6397-irq.c`
- Older MediaTek IRQ backend for MT6323/6328/6331/6397-style chips: tracks three 16-bit interrupt banks, exposes simple enable/disable/set-wake operations, handles parent IRQs in a threaded handler that reads status regs and dispatches mapped child IRQs, and swaps active masks for wake masks via a PM notifier around suspend.
- Integration is chip-ID-driven through register selection in `mt6397_irq_init()`. Risks/study notes: interrupts are enabled by setting bits in `irq_masks_cur[]` and written back wholesale on unlock, and this file registers a PM notifier but no unregister path is visible in the provided subset.
