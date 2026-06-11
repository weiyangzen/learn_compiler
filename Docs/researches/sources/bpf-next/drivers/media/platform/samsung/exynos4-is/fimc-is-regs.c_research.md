# Research: sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is-regs.c

Source group: `group-002210-34cd4b755750`
Grouped report: `Docs/researches/groups/group-002210-34cd4b755750_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/exynos4-is/fimc-is-regs.c`
Purpose: low-level MCUCTL register protocol implementation for talking to FIMC-IS firmware. Important symbols: IRQ clear helpers, `fimc_is_hw_wait_intmsr0_intmsd0()` handshake polling, `fimc_is_hw_set_param()`/`fimc_is_hw_change_mode()`/stream on-off/setfile/sensor control commands, and higher-level wrappers `fimc_is_itf_s_param()` and `fimc_is_itf_mode_change()` that wait for state bits set by the IRQ path. Dependencies: `mcuctl_read/write` and state helpers from `fimc-is.h`, protocol constants from command/param headers, and firmware wait/event logic. Integration role: bridge between shared-memory parameter staging and mailbox command submission. Risks/study notes: most commands assume synchronous firmware acknowledgements and poll/wait on fixed timeouts; `fimc_is_hw_set_isp_buf_mask()` rejects masks with only one bit set, so buffer scheduling policy is firmware-constrained.
