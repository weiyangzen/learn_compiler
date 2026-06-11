# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_dma.c

Source group: `group-002842-1daadb194b67`
Grouped report: `Docs/researches/groups/group-002842-1daadb194b67_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt792x_dma.c`
Purpose: shared MT792x DMA/IRQ engine for interrupt handling, tasklet dispatch, queue prefetch config, DMA enable/disable/reset, RX/TX NAPI polling, and WFSYS reset.

Important symbols/configuration: `mt792x_irq_handler()` and `mt792x_irq_tasklet()` mask/ack interrupts then schedule NAPI by queue class; `mt792x_dma_prefetch()` has chip-family-specific ring prefetch layouts; `mt792x_dma_enable()` programs WFDMA globals and interrupt masks; `mt792x_wpdma_reset()`/`mt792x_wpdma_reinit_cond()` coordinate queue cleanup plus optional subsystem reset.

Dependencies/integration: used by both PCI probe/reset paths and shared PM wake paths; depends on `irq_map` supplied by transport-specific probe code.

Risks/study notes: interrupt masking/unmasking is tightly coupled to NAPI completion callbacks; wrong `irq_map` values would break completion routing. The `mt792x_dma_need_reinit()` check feeds low-power wake recovery and is a critical resume stability hook.
