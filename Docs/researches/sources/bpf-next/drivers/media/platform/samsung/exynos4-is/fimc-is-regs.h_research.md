# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is-regs.h

Source group: `group-002210-34cd4b755750`
Grouped report: `Docs/researches/groups/group-002210-34cd4b755750_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is-regs.h`
Purpose: MCUCTL/PMU register offsets and bit macros for FIMC-IS. Important symbols: register addresses for interrupt generation/status/clear, shared ISSR mailboxes, watchdog, boot base, and PMU ISP power controls; helper prototypes for command/stream/mode/setfile operations. Dependencies: consumed by `fimc-is.c` and `fimc-is-regs.c`. Integration role: hardware/firmware ABI definition at the MMIO level. Risks/study notes: comments describe semantic use of specific ISSR slots, which is essential for reading the mailbox code; register macros expose raw shifts without validation.
